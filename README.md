# [<img src="https://s3.vpndetection.io/vpndetection-public/brand/mark.svg" alt="VPNDetection" height="28"/>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=cloudfront-plugin) VPNDetection for AWS CloudFront

[![release](https://img.shields.io/github/v/release/vpndetection-io/cloudfront-plugin)](CHANGELOG.md)
[![license](https://img.shields.io/github/license/vpndetection-io/cloudfront-plugin)](LICENSE)

A Lambda@Edge function that stands at the door of a CloudFront distribution. It asks the [VPNDetection](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=cloudfront-plugin) API what each visitor is behind, refuses VPNs and Tor, and passes the answer to your origin for everybody it lets in.

AWS WAF can label VPNs and proxies too, for rules in a web ACL. This is for when your application should know: which VPN service, when it was last seen on that address, whether it's a rented home connection, or just an iPhone with Private Relay on.

## Getting Started

[![Launch Stack](https://s3.amazonaws.com/cloudformation-examples/cloudformation-launch-stack.png)](https://console.aws.amazon.com/lambda/home?region=us-east-1#/create/app?applicationId=arn:aws:serverlessrepo:us-east-1:769558552677:applications/vpndetection-cloudfront)

You need an AWS account and [a key](https://app.vpndetection.io/auth/signup?utm_source=readme&utm_medium=referral&utm_campaign=cloudfront-plugin), which is free, without a card, and enough to recognize VPNs, Tor and privacy relays.

**Deploy the function.** **Launch Stack** opens it in AWS's Serverless Application Repository. Tick the box that lets it create an IAM role, and choose **Deploy**. Stay in `us-east-1`, wherever your origin is, since CloudFront only takes functions from there.

Once it's deployed, open its stack in CloudFormation, then **Outputs**. The next two steps need `SettingsSecret` and `FunctionVersion`.

**Give it your key.** Open the `SettingsSecret` link, choose **Retrieve secret value**, then **Edit**, and paste the key next to `VPNDETECTION_API_KEY`.

**Attach it to your site.** In CloudFront, open the distribution, then **Behaviors**, and edit the one that serves your pages:

- Under **Function associations**, set **Viewer request** to **Lambda@Edge** and paste `FunctionVersion`.
- Choose an origin request policy that passes the visitor's headers on: **AllViewer**, or **AllViewerExceptHostHeader** if the origin is API Gateway or a function URL. With no such policy the check still refuses people, but your origin never hears about anybody.

Once CloudFront has rolled the change out, which takes a few minutes, open your site over a VPN. It answers `403`.

## Hold an ad until somebody has read it

On a site for used cars, most ads that ask for a deposit on a car that doesn't exist are written over a VPN. So are some honest ones. The site sets `ACTION` to `log`, so nobody is turned away, and its server holds those ads back until a person has read them:

```python
import json


def listing_status(headers):
    record = json.loads(headers.get("X-VPNDetection") or "{}")
    visitor = record.get("result")
    if visitor is None:
        return "hold"  # no answer: a person can read one ad more
    if visitor.get("is_relay"):
        return "allow"
    if visitor.get("is_tor") or visitor.get("is_vpn"):
        return "hold"
    return "allow"
```

The header is JSON, here with most of `result` left out:

```json
{
  "ip": "185.65.134.1",
  "matched": true,
  "signals": ["vpn"],
  "result": { "ip": "185.65.134.1", "is_vpn": true, "is_relay": false, "location": { "country": "NL" } }
}
```

`matched` is whether the visitor fits `BLOCK`. When no answer came, `error` stands in place of `result`. A header of that name from the visitor never gets through, on allowed paths either. But somebody who reaches your origin without CloudFront can write what they like. Close that way in with a secret header: CloudFront adds one to every request it sends if you give the origin a custom header, and your server refuses whoever comes without it.

And don't let CloudFront cache a page that depends on the header. It would show one visitor's page to the next.

## What to put in BLOCK

| Signal | Who comes from there | Your key |
| --- | --- | --- |
| `vpn` | people on a VPN service, and on VPN servers somebody runs for themselves | any |
| `tor` | people on Tor | any |
| `relay` | iPhone users with iCloud Private Relay, offices behind a company gateway | any |
| `hosting` | servers: scripts and bots, but also webhooks and uptime monitors | a paid plan |
| `pubproxy` | whoever uses an open proxy | a paid plan that includes it |
| `resproxy` | whoever rents a home connection as a proxy, and the home's own people | a paid plan that includes it |
| `mobproxy` | the same with a phone's connection, whose address many phones share | a paid plan that includes it |
| `dcproxy` | proxies that run in a datacenter | a paid plan that includes it |
| `ispproxy` | proxies that run in a datacenter on an internet provider's addresses, so they look like homes | a paid plan that includes it |
| `smtp` | addresses with a mail server on them, which homes and phones hardly ever have | a paid plan that includes it |

[Pricing](https://vpndetection.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=cloudfront-plugin) says which paid plan answers what. The function's log mentions a signal that your key doesn't answer. It never matches.

Before you go beyond `vpn,tor`:

1. Set `ACTION` to `log` and read the log for a few days. You see everybody the new signal would have refused.
2. For `hosting`, put the paths that machines call, such as `/webhooks/`, in `ALLOW_PATHS`. Search engines get in by themselves if your key's answers have the `bot` object. Otherwise add the ranges they publish to `ALLOW_IPS`.
3. For `resproxy` and `mobproxy`, remember who shares the address: the family at home, or everybody on that phone network.

`relay` is its own case. People on [iCloud Private Relay](https://docs.vpndetection.io/guides/relays?utm_source=readme&utm_medium=referral&utm_campaign=cloudfront-plugin) are only judged by it, even if the address also counts as a server or a proxy.

## Settings

Everything is in the one secret that `SettingsSecret` links to. The function reads it again every five minutes, so a change needs no deploy.

| Key | Default | What it does |
| --- | --- | --- |
| `VPNDETECTION_API_KEY` | | your key |
| `BLOCK` | `vpn,tor` | the signals to act on. Set to nothing, it acts on nobody |
| `ACTION` | `block` | `block` refuses with a `403`, `log` lets the visitor in, marked |
| `ALLOW_PATHS` | | path prefixes to skip, such as `/webhooks/, /robots.txt` |
| `ALLOW_IPS` | | addresses and ranges that are never checked, such as `203.0.113.7, 2001:db8::/32` |
| `BLOCK_MESSAGE` | | your own sentence for a refused visitor |
| `FORWARD` | `true` | whether your origin gets the answer |
| `FAIL_CLOSED` | `false` | `true` refuses whoever couldn't be looked up |
| `TIMEOUT_MS` | `2500` | the longest a lookup may hold up a request |
| `CACHE_TTL` | `3600` | how many seconds an answer is kept |

A path has to stay inside the prefix that `ALLOW_PATHS` names. `/webhooks/..%2Fadmin` is checked although it starts with an allowed prefix, and `/webhooks/group%2Fproject` isn't.

If a request carries `X-Original-URL`, `X-Rewrite-URL`, `X-Script-Name`, `SCRIPT_NAME` or `PATH_INFO`, your server may serve a different page. In that case `ALLOW_PATHS` doesn't skip the check. An address in `ALLOW_IPS` still goes through.

## Costs and failures

CloudFront runs many copies of the function at once, and each keeps its own answers for an hour. So a visitor can cost a few lookups, and a page with forty pictures can bring several copies into play. Give your static files a behavior of their own, such as `/assets/*`, with no function on it. AWS charges for the function's requests and run time, and for the secret.

A visitor without an answer gets in, unless `FAIL_CLOSED` is `true`. CloudFront stops a function after 5 seconds, so a lookup never takes more than 4, whatever `TIMEOUT_MS` says. A new copy of the function that can't read its secret lets everybody in, `FAIL_CLOSED` or not, and tries again after three seconds.

A value that makes no sense, such as `BLOCK` naming a signal there isn't, means nobody is checked until you correct it. A key that is no setting, such as `ALLOW_PATH`, does nothing.

The log tells you about both. You find it in CloudWatch, under `/aws/lambda/us-east-1.` and the stack's name. Look in the region closest to the visitor, since that's where the function ran.

## Updating and removing

To update, choose **Launch Stack** again and give it the same application name as before, then paste the new `FunctionVersion` into the behavior. The secret keeps your key and settings.

To remove it, take it out of the behavior first. AWS needs a few hours to clear its copies from the edge, and until then it refuses to delete the stack.

## What it sends

The visitor's address and your key leave your AWS account, for `https://api.vpndetection.io`. Nothing else does.

## Development

`npm test` builds the function and runs it against stand-ins for Secrets Manager and the API. `npm run e2e` does it again inside AWS's own Lambda image, and needs Docker.

To deploy a copy you've changed, you need Node.js 22 or newer and the [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html), signed in to your account:

```bash
git clone https://github.com/vpndetection-io/cloudfront-plugin.git vpndetection-cloudfront
cd vpndetection-cloudfront
npm install
npm run build
sam deploy --stack-name vpndetection --region us-east-1 --capabilities CAPABILITY_IAM --resolve-s3
```

A copy deployed this way is updated this way too: `git pull`, then the last three commands again.

## Other Libraries

There are official VPNDetection client libraries available for many languages including PHP, Python, Go, Java, Ruby, and many popular frameworks such as Django, Rails, and Laravel. See our GitHub at https://github.com/vpndetection-io for more.

## About VPNDetection

VPN Detection API: Accurate anonymity detection identifying VPNs, residential proxies, hosting servers, Tor nodes, CDNs, relays and more.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.vpndetection.io/vpndetection-public/brand/logo-dark.svg"><img src="https://s3.vpndetection.io/vpndetection-public/brand/logo.svg" alt="VPNDetection" height="40"/></picture>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=cloudfront-plugin)

## License

This project is licensed under the [MIT License](LICENSE).
