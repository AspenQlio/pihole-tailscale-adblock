# Pi-hole + Tailscale Adblock v1.0.0 - Release Notes

**This is a documentation-only release.** No installer, script or configuration file ships with this tag; the repository is a guide. `v1.0.0` marks the first version of the documentation whose architecture, regex rules and release notes are complete and reviewed.

First stable version of the documentation for the home DNS blocking lab built with a Raspberry Pi, Pi-hole and Tailscale.

## Added

- **Mermaid architecture diagram** in the README `Architecture` section: client devices (laptop, phone on mobile data, other tailnet devices), the tailnet with its global nameserver and the "Override local DNS" setting, the Raspberry Pi running `tailscaled` (`100.x.x.x`) and Pi-hole on port 53, the sinkhole reply, the upstream resolver, and the optional exit node path.
- **Traffic notes table** next to the diagram, separating the DNS query path from the exit node path.
- **`docs/DNS_REGEX_RULES.md`**: a dedicated guide to regex filters for dynamic ad, tracking and telemetry hostnames, covering Pi-hole regex syntax, twelve ready-to-use rules with a false positive warning for each, testing with `pihole-FTL regex-test`, `pihole -q`, `dig` and the web interface, and a best practices section.
- **`Resources` section** in the README, linking the regex guide, the roadmap and these release notes.

## Changed

- The README `Architecture` section now keeps the original explanation and adds the diagram plus the traffic notes table, so the text and the picture agree.
- The README `Usage` section points to the regex guide for dynamic domains that static blocklists miss.
- These release notes were rewritten: the previous draft was a planning note with an "before publishing" checklist; this version describes what the release actually contains, in the same language as the rest of the documentation.
- The release notes link in the README was verified against the file on disk (`docs/RELEASE_NOTES_v1.0.0.md`).

## Scope

- Step-by-step Pi-hole installation.
- Tailscale integration to use the DNS resolver outside the local network.
- Global nameserver configuration and local DNS override.
- Verification with DNS queries and Pi-hole logs.
- Regex rules for dynamic advertising and tracking domains.
- Notes on real problems found: Android DNS behaviour, listening mode and DNS override.

## Technical highlights

- Tailscale as the secure transport for DNS queries, with no port forwarding and no public resolver exposure.
- Clear separation between the LAN address and the tailnet address of the Raspberry Pi.
- Regex rules that follow rotating subdomains instead of chasing individual hostnames.
- Documented issues around Android, listening mode and DNS override.

## Known limitations

- The diagram is Mermaid source, so it renders on GitHub but not in plain text viewers.
- The regex rules are examples validated against Pi-hole behaviour, not a maintained blocklist. Vendors rotate hostnames and rules need periodic review.
- Screenshots are limited to the Pi-hole login page; the query log is described in text.

## Tagging

This release was prepared without creating the tag. To publish it, from the repository root, after the commits are in place:

```bash
git tag -a v1.0.0 -m "docs: release v1.0.0 of the Pi-hole + Tailscale documentation"
git push origin v1.0.0
```

Do not run the second command until the documentation review is final and no private IP addresses, hostnames or credentials appear in `screenshots/`.
