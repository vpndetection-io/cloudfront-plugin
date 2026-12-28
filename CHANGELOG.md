# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.0.2 - 2026-12-28

### Fixes

- Check a path that steps out of `ALLOW_PATHS` around a NUL, such as `/webhooks/%252e%252e%00x` or `/webhooks/%2%00e%2%00e%00x`: it was let through with no lookup ([`19e52a9`](https://github.com/vpndetection-io/cloudfront-plugin/commit/19e52a934f438404857e280e001aa9d0d0a2d252)) ([`a9d6763`](https://github.com/vpndetection-io/cloudfront-plugin/commit/a9d6763c400807d99cf3b83987050f8378b46096))
- Keep a login out of the log when the base URL is typed without `https://` in front ([`19e52a9`](https://github.com/vpndetection-io/cloudfront-plugin/commit/19e52a934f438404857e280e001aa9d0d0a2d252))
- Go on asking about the next visitor after a gateway answers one lookup with a `403` page of its own, which stopped every lookup for half a minute ([`19e52a9`](https://github.com/vpndetection-io/cloudfront-plugin/commit/19e52a934f438404857e280e001aa9d0d0a2d252))

## 1.0.1 - 2026-12-27

### Fixes

- Check a path that steps out of `ALLOW_PATHS` behind an encoded tab, NUL or `?`, such as `/webhooks/%2e%09%2e/admin`: it was let through with no lookup ([`ff81357`](https://github.com/vpndetection-io/cloudfront-plugin/commit/ff8135744c285889dda165733b66ac8f406f9c25))
- Keep `location` and `asn` in the header of a very long answer, which held the flags alone ([`ff81357`](https://github.com/vpndetection-io/cloudfront-plugin/commit/ff8135744c285889dda165733b66ac8f406f9c25))

## 1.0.0 - 2026-12-27

### Features

- Refuse visitors on a VPN or Tor at CloudFront's edge, or let them in and tell your origin what they're behind ([`899e66c`](https://github.com/vpndetection-io/cloudfront-plugin/commit/899e66cf3e9127d0a7984f9ca2794f07fc5a9802))
