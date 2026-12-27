# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.0.1 - 2026-12-27

### Fixes

- Check a path that steps out of `ALLOW_PATHS` behind an encoded tab, NUL or `?`, such as `/webhooks/%2e%09%2e/admin`: it was let through with no lookup ([`ff81357`](https://github.com/vpndetection-io/cloudfront-plugin/commit/ff8135744c285889dda165733b66ac8f406f9c25))
- Keep `location` and `asn` in the header of a very long answer, which held the flags alone ([`ff81357`](https://github.com/vpndetection-io/cloudfront-plugin/commit/ff8135744c285889dda165733b66ac8f406f9c25))

## 1.0.0 - 2026-12-27

### Features

- Refuse visitors on a VPN or Tor at CloudFront's edge, or let them in and tell your origin what they're behind ([`899e66c`](https://github.com/vpndetection-io/cloudfront-plugin/commit/899e66cf3e9127d0a7984f9ca2794f07fc5a9802))
