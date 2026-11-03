# DNS Regex Rules for Dynamic Ads and Telemetry

Blocklists contain fixed hostnames. Modern ad tech and app telemetry do not: they invent a new subdomain for every impression, install or session. In this guide the Pi-hole listens on port `53`, and Tailscale forces every client in the tailnet to use it, so a single regex covers every device at home and on mobile data.

This document covers the syntax Pi-hole uses, twelve filters that catch those rotating hostnames, how to test them safely, and the failure modes to watch for.

---

## 1. What a Pi-hole regex is

A Pi-hole regex is a POSIX extended regular expression evaluated against the queried domain name. Pi-hole ships three different rule types:

| Type | Example | Matches |
| --- | --- | --- |
| Exact deny | `ads.example.com` | That hostname and nothing else |
| Wildcard deny | `--wild` entry | The domain and all subdomains |
| Regex deny | `^ad[sx]?[0-9]*\.` | Anything the pattern describes |

Regex rules exist because wildcards only cover `domain` plus subdomains, while regex can describe a shape: "one random label, then `.criteo.com`".

Three behaviours matter more than the syntax itself:

1. Matching is **partial by default**. Without `^` and `$`, `doubleclick` matches `some.doubleclick.net`, `notdoubleclick.com` and `doubleclick.net.evil.example`. Anchor your patterns.
2. Matching is **case-insensitive**. Domain names are case-insensitive, so write `[a-z0-9]` and do not worry about capitals.
3. The dot is a **wildcard**. `.com` matches `xcom` and `9com`. Write `\.com`. This is the single most common reason a rule blocks too much.

## 2. Syntax you will actually use

| Token | Meaning | Notes for DNS rules |
| --- | --- | --- |
| `domain` | Literal characters | Dots must be escaped: `example\.com` |
| `^` | Start of the domain | `^ad` matches `adserver.net`, not `myad.net` |
| `$` | End of the domain | `\.net$` does not match `x.net.example.com` |
| `.` | Any single character | Almost always a bug; escape it |
| `.*` | Any run of characters, including none | Needed for optional prefixes and suffixes |
| `[a-z0-9-]` | One character from the set | Hyphen last or first inside the brackets |
| `[...]+` | One or more of the set | Matches a single DNS label such as `a1b2c3` |
| `(a\|b)` | Alternation | `\.(com\|net)$` |
| `{2,}` | Repetition bound | `[0-9]{2,}` means two or more digits |
| `\.` | A literal dot | Required between labels |

Anchor strategy:

| Pattern | Effect |
| --- | --- |
| `^[a-z0-9-]+\.criteo\.com$` | Exactly one label before `criteo.com` |
| `^([a-z0-9-]+\.)*criteo\.com$` | One or more labels before `criteo.com` |
| `\.criteo\.com$` | Any depth, including the apex |
| `criteo\.com` | Anywhere in the name, including `criteo.com.evil.example` |

The first two are deliberate; the third is a convenience; the fourth is a mistake.

## 3. Twelve rules for dynamic ads and telemetry

Each rule lists what it catches, a copy-paste line, and what it can break. Add them one at a time, not as a batch, so a bad rule is easy to identify and revert.

### Rule 1 - Generic ad host prefix

```
^ad[sx]?[0-9]*\.
```

Matches hostnames that start with `ad`, `ads`, `adx`, `ad2`, `ads3` and similar, such as `ads.tracker.example` or `adx9.vendor.net`. It is the cheapest way to catch first-party ad servers with numbered hosts.

**False positives:** it also hits internal names like `ads.corp.example`, `ads.legitvendor.com` when the vendor is not an ad network, and the `.ad` country domain if it ever appears as the first label. Check the Query Log for the client that queried it before keeping it.

### Rule 2 - Google page ad hosts

```
^pagead[0-9]*\.
```

Covers `pagead2.googlesyndication.com` and its numbered siblings, which serve display ads on third-party pages.

**False positives:** if you work with Google Ads or measure ad placements, this blocks the preview and reporting endpoints too. It does not block Google Search itself, but ad slots inside search results disappear, which some users notice as layout shifts.

### Rule 3 - DoubleClick, any subdomain

```
\.doubleclick\.net$
```

Catches every `stats.g.doubleclick.net`, `googleads.g.doubleclick.net`, `adclick.g.doubleclick.net` and the apex, while the trailing `$` prevents matching `doubleclick.net.example.com`.

**False positives:** some publishers route legitimate click-tracking through DoubleClick; if a newsletter link or a "verify your subscription" button stops working, allowlist that exact hostname instead of dropping the rule. Video players may also stall for a few seconds while the beacon times out.

### Rule 4 - Moat viewability beacons

```
^[a-z0-9-]+\.moatads\.com$
```

Moat creates a fresh random label per impression, so a static blocklist only ever catches yesterday's names.

**False positives:** it only matches a single random label. If the vendor later nests two labels, the rule silently stops working, and you should extend it to `^([a-z0-9-]+\.)*moatads\.com$`. Blocking viewability beacons can also make a video player hang until its measurement timeout expires.

### Rule 5 - Xandr / AppNexus exchange

```
^[a-z0-9-]+\.adnxs\.com$
```

Covers per-impression exchange hosts such as `ib.adnxs.com` and `secure.adnxs.com` under a single rule.

**False positives:** ad-funded video and news sites may wait on this host before rendering the player. The page still loads, but the player can show a spinner for the length of the timeout. If a site becomes unusable, allowlist the specific hostname.

### Rule 6 - Criteo retargeting

```
^[a-z0-9-]+\.criteo\.(com|net)$
```

Catches Criteo's rotating bid and impression hosts on both the `.com` and `.net` domains.

**False positives:** Criteo also powers product recommendation carousels on retail sites. Blocking it can leave empty "you may also like" blocks, which looks like a broken page rather than a blocked ad.

### Rule 7 - Firebase and Google Analytics measurement

```
^[a-z0-9-]+\.app-measurement\.com$
```

Mobile SDKs get their own random subdomain on `app-measurement.com`, which is why static lists never fully cover it. Blocking this stops a large share of in-app analytics.

**False positives:** some Android apps use the same endpoint for Firebase Remote Config or feature flags. Blocking can freeze an app on an old configuration, or cause a visible retry loop on first launch. Test your main apps after enabling it.

### Rule 8 - AppsFlyer install attribution

```
^[a-z0-9-]+\.appsflyer\.com$
```

Covers the per-app measurement hosts used to attribute installs, deep links and in-app events.

**False positives:** referral programs, invite codes and some onboarding flows depend on attribution and can silently lose credit. The app usually still works, but a user who installs through your referral link may never be counted.

### Rule 9 - Branch deep links

```
^[a-z0-9-]+\.branch\.io$
```

Blocks the Branch API hosts that resolve app-to-app deep links and share links.

**False positives:** this is the most disruptive rule in the list. Password reset links, shared content links and "open in app" banners that route through Branch will break. Keep it only if you do not rely on app links.

### Rule 10 - Telemetry host prefix

```
^telemetry[0-9]*\.
```

Catches `telemetry.vendor.com`, `telemetry2.iotvendor.net` and similar device and app telemetry endpoints, including cheap IoT gear that reports to its own hostname.

**False positives:** `telemetry.mycompany.com` or `telemetry.home.arpa` also match, so internal monitoring and dashboards stop resolving. This is a good rule to scope by client group in Pi-hole instead of applying globally.

### Rule 11 - Sentry crash reporting

```
^[a-z0-9-]+\.sentry\.io$
```

Blocks crash and performance reports sent to Sentry's hosted ingestion hosts, which use a random label per project.

**False positives:** any app *you* develop with Sentry stops reporting errors, which is exactly when you need the data. Runtime behaviour is unchanged, but debugging a crash becomes guesswork. Exempt your own projects by allowlisting their ingestion hostname.

### Rule 12 - Amazon device metrics

```
^device-metrics-us[0-9-]*\.amazon\.com$
```

Covers the Fire TV, Echo and Kindle metrics collectors, which use numbered and regional hostnames.

**False positives:** Fire devices can retry setup, delay over-the-air updates, or lose some voice features. If a Fire TV starts asking to re-register, this rule is the first suspect.

## 4. Testing a rule

### With `pihole-FTL regex-test` (the real tester)

This runs a domain against a pattern, or against every regex already in the gravity database, without touching the live configuration:

```bash
# Test one domain against one pattern
pihole-FTL regex-test doubleclick.net '\.doubleclick\.net$'

# Test one domain against every regex currently in the database
pihole-FTL regex-test doubleclick.net

# Check the exit code in a script
pihole-FTL regex-test doubleclick.net '^pagead[0-9]*\.'
echo $?    # 0 = match, 2 = no match, 1 = error in the expression
```

The exit code makes it usable in CI or a shell loop:

```bash
for d in ad2.example.com ads3.example.net myad.example.org; do
  if pihole-FTL regex-test "$d" '^ad[sx]?[0-9]*\.'; then
    echo "blocked: $d"
  else
    echo "allowed: $d"
  fi
done
```

Always test the negative case too. A rule that matches everything is worse than no rule.

### With `pihole -q`

`pihole -q` searches the lists and the local rules for a domain. It does not evaluate a regex, so use it to answer "is this domain already covered?" rather than "does my pattern work?":

```bash
pihole -q doubleclick.net
pihole -q -exact doubleclick.net      # disable partial matching
pihole -q -adlist doubleclick.net     # show only blocklists that contain it
```

If `pihole -q` reports nothing, a regex rule is what you need.

### With `dig` after applying the rule

```bash
pihole --regex '^ad[sx]?[0-9]*\.'    # adding a rule reloads DNS automatically
dig @100.x.x.x ad2.tracker.example +short
```

A blocking answer of `0.0.0.0` or `::` means the rule fired. If the domain resolves normally, the pattern did not match; go back to `pihole-FTL regex-test` and fix the anchors.

### From the web interface

1. Open `http://<raspberry-tailscale-ip>/admin`.
2. Go to **Domains** and select the **Regex** tab. Add the expression there. This is the GUI equivalent of `pihole --regex`, and it is safer than editing files by hand.
3. Go to **Tools > Query Log** and search the domain. Each entry shows whether it was blocked and by which rule, and the partial-matching toggle behaves like `pihole -q -exact`.
4. Go to **Tools > Audit** to see permitted domains that no list covers. This is the practical "audit mode": you review what your devices actually query before you write a rule for it.

Because Tailscale forces every client to this resolver, a rule added from your phone while on mobile data is active for the whole tailnet within seconds.

## 5. Best practices

- **Start in audit mode.** Watch **Tools > Audit** and the Query Log for a week. Write a rule for a domain you have seen, not for a category you read about.
- **Add one rule at a time.** Note the date in a comment or in this repository. When something breaks, you know where to look.
- **Do not block CDNs blindly.** Hosts under `cloudfront.net`, `akamaihd.net`, `azureedge.net` and `gstatic.com` serve both ads and the site you are reading. A broad CDN rule breaks pages; a stray ad is cheaper than a broken checkout.
- **Prefer the narrowest pattern that works.** `^[a-z0-9-]+\.` beats `.*` because it cannot swallow an unrelated suffix.
- **Escape the dots and anchor the ends.** `\.doubleclick\.net$`, never `.doubleclick.net`.
- **Keep an allowlist escape hatch.** An allowlist entry wins over a blocking rule in Pi-hole, so you can rescue a domain without deleting the rule for everything else.
- **Scope by client group when in doubt.** A telemetry rule that is fine on a phone may break a work laptop.
- **Re-check after upgrades.** Pi-hole v6 changed the CLI surface (`pihole allow` / `pihole deny`, `pihole-FTL regex-test`). Old tutorials that use `pihole -w` or `pihole -b` still work in some versions but are deprecated.
- **Retest quarterly.** Vendors rotate hostnames; a rule that matched last year may be dead weight now, and a rule that matched exactly may need `.*` to keep up.
- **Verify the negative case.** Before committing a rule, confirm that a legitimate domain such as `example.com` still resolves.

## 6. References

- Pi-hole regex tutorial: <https://docs.pi-hole.net/regex/tutorial/>
- Pi-hole regex test mode: <https://docs.pi-hole.net/regex/testmode/>
- Pi-hole command reference: <https://docs.pi-hole.net/main/pihole-command/>
