# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.0.13 - 2027-01-02

### Fixes

- Check visitors who ask for `/assets/img%c0%ae%c0%ae%00x` when `ALLOW_PATHS` names `/assets`. Some older servers read that as the folder above, and it skipped the check, as it did with full-width dots. ([`6ee50ef`](https://github.com/vpndetection-io/cloudfront-plugin/commit/6ee50ef5a01560e9d1225cf8f31b39ade88a5978))

## 1.0.12 - 2027-01-02

### Fixes

- Check visitors who ask for `/assets../admin` when `ALLOW_PATHS` names `/assets`. A server that maps the path to a folder can open the one above it. A folder name further down that ends in two dots counts too, and so do more ways to end a path early, such as `/files/.%00x`. ([`d8481cc`](https://github.com/vpndetection-io/cloudfront-plugin/commit/d8481cc881a5c422ae3694026be84fc8053641d6)) ([`0e03641`](https://github.com/vpndetection-io/cloudfront-plugin/commit/0e03641b72e07686c6ac4da78707b2f028a9f822))

## 1.0.11 - 2027-01-01

### Fixes

- Check visitors on a path in `ALLOW_PATHS` when the request carries `X-Script-Name`, `SCRIPT_NAME` or `PATH_INFO`, which can send your server to another page. More ways to write a path that leaves an allowed folder are checked too. ([`1dfedde`](https://github.com/vpndetection-io/cloudfront-plugin/commit/1dfeddeeedb767e9f2c7dfe424bdf6fa4a868674))

## 1.0.10 - 2026-12-31

### Fixes

- Check visitors even on a path in `ALLOW_PATHS` when `X-Original-URL` or `X-Rewrite-URL` can send them to another page. The check also covers more ways to write a path that can leave the allowed folder. ([`9689199`](https://github.com/vpndetection-io/cloudfront-plugin/commit/9689199ef42860d0fc46a6dddd28ab72af20fb97))

## 1.0.9 - 2026-12-31

### Fixes

- Look up one more spelling of a path that can step out of `ALLOW_PATHS`, such as `/webhooks/%E9.%E9.%FFadmin`. It was let through with no lookup, though some servers read the parent folder in it. A file name whose initials are written in KOI8-R can be looked up now too ([`da4cfda`](https://github.com/vpndetection-io/cloudfront-plugin/commit/da4cfdad3693dfcb47237e68cdedcddbfd9e18cb))

## 1.0.8 - 2026-12-30

### Fixes

- Look up three more spellings of a path that can step out of `ALLOW_PATHS`, such as `/webhooks/.%80.%E9admin`. They were let through with no lookup, though some servers read the parent folder in them ([`1f762eb`](https://github.com/vpndetection-io/cloudfront-plugin/commit/1f762ebab51012ef1b4764615583cd4300fc596e), [`cbd9c4e`](https://github.com/vpndetection-io/cloudfront-plugin/commit/cbd9c4e6ae917a8400f9ff37271f0ce273e37ae6))
- Leave names of emoji written as `%ud83d%ude00` alone under `ALLOW_PATHS`. One such as `😀.😀.😀x.pdf` was looked up, and its visitor could be refused ([`1f762eb`](https://github.com/vpndetection-io/cloudfront-plugin/commit/1f762ebab51012ef1b4764615583cd4300fc596e), [`cbd9c4e`](https://github.com/vpndetection-io/cloudfront-plugin/commit/cbd9c4e6ae917a8400f9ff37271f0ce273e37ae6))
- Take a `VPNDETECTION_BASE_URL` with an empty login, such as `https://@api.example.com`. It was refused as one with an `@` in its path ([`1f762eb`](https://github.com/vpndetection-io/cloudfront-plugin/commit/1f762ebab51012ef1b4764615583cd4300fc596e), [`cbd9c4e`](https://github.com/vpndetection-io/cloudfront-plugin/commit/cbd9c4e6ae917a8400f9ff37271f0ce273e37ae6))

## 1.0.7 - 2026-12-30

### Fixes

- Look up more paths that can step out of `ALLOW_PATHS`, such as `/webhooks/..%E9admin`. They were let through with no lookup, though some servers read `/admin` or its parent folder in them ([`855f93b`](https://github.com/vpndetection-io/cloudfront-plugin/commit/855f93b1adae4a9906a9f875194e1d1c0f5c03bc), [`aff2a39`](https://github.com/vpndetection-io/cloudfront-plugin/commit/aff2a3920fced642b5d3ee127e7de998ed6023eb), [`3b81d6e`](https://github.com/vpndetection-io/cloudfront-plugin/commit/3b81d6ee1f2c84f867c140807ccbd9c814cf813e))
- Leave more ordinary names alone under `ALLOW_PATHS`. One such as `. notes.txt` or `5¥. Sale.pdf` was looked up, and its visitor could be refused ([`855f93b`](https://github.com/vpndetection-io/cloudfront-plugin/commit/855f93b1adae4a9906a9f875194e1d1c0f5c03bc), [`aff2a39`](https://github.com/vpndetection-io/cloudfront-plugin/commit/aff2a3920fced642b5d3ee127e7de998ed6023eb), [`3b81d6e`](https://github.com/vpndetection-io/cloudfront-plugin/commit/3b81d6ee1f2c84f867c140807ccbd9c814cf813e))

## 1.0.6 - 2026-12-29

### Fixes

- Check more paths that can step out of `ALLOW_PATHS`, such as `/webhooks/..%ff/admin` or one with an invisible character between its dots. They were let through with no lookup, though some servers read `/admin` in them ([`a4e4176`](https://github.com/vpndetection-io/cloudfront-plugin/commit/a4e4176168e00c83e59f0923e626ddccdc7adad5)) ([`41e0983`](https://github.com/vpndetection-io/cloudfront-plugin/commit/41e098394106015030c32bbf9df2a8d16dc4145f)) ([`6e65304`](https://github.com/vpndetection-io/cloudfront-plugin/commit/6e65304c33fb64807ec44c65b3d5e03305082030)) ([`2fed6d9`](https://github.com/vpndetection-io/cloudfront-plugin/commit/2fed6d99832170f1659f9279bd1c90804a7785c5))
- Name a `VPNDETECTION_BASE_URL` with an `@` in its path as a wrong setting. The vpndetection library refuses one since 6.5.1, which the last release took, and no visitor was checked ([`a4e4176`](https://github.com/vpndetection-io/cloudfront-plugin/commit/a4e4176168e00c83e59f0923e626ddccdc7adad5))

## 1.0.5 - 2026-12-29

### Fixes

- Take vpndetection 6.5.1, which refuses a base URL that has an `@` past its host ([`8c16212`](https://github.com/vpndetection-io/cloudfront-plugin/commit/8c1621261031d8d9d6a7201184d7dc5e9fecc1be))

## 1.0.4 - 2026-12-28

### Fixes

- Check a path under an `ALLOW_PATHS` prefix that spells a dot or a slash with a look-alike, such as `/webhooks/%e2%80%a5/admin` or one with full-width dots: it was let through with no lookup, though some servers read `/admin` in it ([`a1dc2e0`](https://github.com/vpndetection-io/cloudfront-plugin/commit/a1dc2e03a746aeadc36342e3c2e8c8d17c1ad5b0)), ([`64045b6`](https://github.com/vpndetection-io/cloudfront-plugin/commit/64045b68fc9503287bf785044339505eb0151b7a))

## 1.0.3 - 2026-12-28

### Fixes

- Check a path under an `ALLOW_PATHS` prefix that spells a dot or a slash in a way some older servers still read, such as `/webhooks/%c0%ae%c0%ae/admin` or `/webhooks/%u002e%u002e/admin`: it was let through with no lookup ([`aade342`](https://github.com/vpndetection-io/cloudfront-plugin/commit/aade342552caa631feec4b85d482f877c24f0e99)) ([`972cd36`](https://github.com/vpndetection-io/cloudfront-plugin/commit/972cd36349951b1274e8cb8c9d6d5c2d554cfadf))
- Say in the log when a lookup is answered as a bad request, as with a wrong `VPNDETECTION_BASE_URL`. Nobody was checked and nothing said so ([`aade342`](https://github.com/vpndetection-io/cloudfront-plugin/commit/aade342552caa631feec4b85d482f877c24f0e99)) ([`a609e8d`](https://github.com/vpndetection-io/cloudfront-plugin/commit/a609e8dc8711c69d66a16d1aff6cc400b7f67e62))
- End a lookup after 4 seconds at most, so that one with no answer counts as failed. With a longer `TIMEOUT_MS`, the lookups didn't rest in an outage, and the header left out the visitor's address ([`a25bfc7`](https://github.com/vpndetection-io/cloudfront-plugin/commit/a25bfc740fc3eec841f067f5ed570958423382ac))
- Take SDK 6.5.0 ([`7767faf`](https://github.com/vpndetection-io/cloudfront-plugin/commit/7767faf0d754b3eb802b81cc792ec554e1b89886))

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
