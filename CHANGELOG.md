# Changelog

## [1.3.0](https://github.com/Olensys/terraform-aws-acm-certificate/compare/v1.2.0...v1.3.0) (2026-12-26)


### Features

* default key_algorithm to EC_secp384r1 ([#13](https://github.com/Olensys/terraform-aws-acm-certificate/issues/13)) ([d13d5e2](https://github.com/Olensys/terraform-aws-acm-certificate/commit/d13d5e2097283b8e21f5c9ae0d49b5974860b179))

## 1.3.0

### Behaviour changes

`key_algorithm` now defaults to `EC_secp384r1` and no longer accepts `EC_prime256v1`. Certificates created with the old default are replaced on upgrade. Set `key_algorithm = null` to upgrade without a replacement.

When the certificate is replaced:

* Its ARN changes. If another stack still uses the old ARN, the apply fails after about 20 minutes, when deleting the old certificate times out.
* Turn on validation waiting before upgrading: leave `validation.wait` on, and with `validation.method = "external"` pass `validation.external_record_fqdns`. Otherwise the listener or CloudFront update can fail because the new certificate is still pending.
* Additional SNI certificates (`aws_lb_listener_certificate`) are detached before the new certificate is ready, so those hostnames break in the meantime.
* With `validation.method = "external"`, key DNS records created with `for_each` by domain before upgrading (see the README), or the plan can fail with `Invalid for_each argument`.
* With `validation.method = "route53"`, the upgrade can delete the validation CNAME that ACM needs for renewal when a `create_before_destroy` resource uses `arn`. Run a second apply to restore it.

## [1.2.0](https://github.com/Olensys/terraform-aws-acm-certificate/compare/v1.1.0...v1.2.0) (2026-11-14)


### Features

* add key_algorithm ([#11](https://github.com/Olensys/terraform-aws-acm-certificate/issues/11)) ([e930ec1](https://github.com/Olensys/terraform-aws-acm-certificate/commit/e930ec152f888e34b19c80330440f193e16882ce))


### Bug Fixes

* **examples:** request the apex_wildcard certificate under the test subdomain ([#9](https://github.com/Olensys/terraform-aws-acm-certificate/issues/9)) ([423eb7e](https://github.com/Olensys/terraform-aws-acm-certificate/commit/423eb7eb40cf87c50783e16d658450be474ba9ee))
* **examples:** validate the example certificate through Cloudflare ([#7](https://github.com/Olensys/terraform-aws-acm-certificate/issues/7)) ([958415d](https://github.com/Olensys/terraform-aws-acm-certificate/commit/958415d81b2a1011c22039a6b8c9a69401460f9f))
* tag the examples' resources through the naming module ([#12](https://github.com/Olensys/terraform-aws-acm-certificate/issues/12)) ([8ea5683](https://github.com/Olensys/terraform-aws-acm-certificate/commit/8ea5683978cd278fb8024d1afc5d0ba00cd4a36b))

## [1.1.0](https://github.com/Olensys/terraform-aws-acm-certificate/compare/v1.0.3...v1.1.0) (2026-10-25)


### Features

* wait for issuance with external DNS validation ([#4](https://github.com/Olensys/terraform-aws-acm-certificate/issues/4)) ([4e2d532](https://github.com/Olensys/terraform-aws-acm-certificate/commit/4e2d532a917890f772fbcc133fa122c6b30cea12))

### Behaviour changes

With `validation.method = "external"`, passing `validation.external_record_fqdns` makes the module wait for issuance; `arn` and `id` then depend on that wait. Without it behaviour is unchanged.

## [1.0.3](https://github.com/Olensys/terraform-aws-acm-certificate/compare/v1.0.2...v1.0.3) (2026-10-24)


### Bug Fixes

* **examples:** unique application slug so concurrent integration runs do not collide ([#2](https://github.com/Olensys/terraform-aws-acm-certificate/issues/2)) ([565d019](https://github.com/Olensys/terraform-aws-acm-certificate/commit/565d0190d317dc9e9eba2b93a0e0e0a5263c9d3b))

## [1.0.2](https://github.com/Olensys/terraform-aws-acm-certificate/compare/v1.0.1...v1.0.2) (2026-10-24)


### Bug Fixes

* run integration on change and weekly instead of nightly ([a588c89](https://github.com/Olensys/terraform-aws-acm-certificate/commit/a588c89029fa6845ea78df5941aeba9f8ae8e6ad))

## 1.0.1

### Fixes

- render declared provider constraints and skip .terraform in trivy scans
- declare terraform and provider versions in examples
- de-duplicate validation records by record name

## 1.0.0

- ACM certificate with DNS validation, EC P-256 key and create-before-destroy.
- `validation.method = "route53"` creates the records and waits for issuance; `"external"` emits `validation_records` in the `terraform-cloudflare-dns` record shape.
- Wraps `terraform-aws-modules/acm/aws` 6.3.1.
