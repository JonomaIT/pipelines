# Changelog

## [2.14.0](https://github.com/JonomaIT/pipelines/compare/v2.13.5...v2.14.0) (2026-12-30)


### Features

* **cloudfront:** show the site's 404 page for missing paths ([#62](https://github.com/JonomaIT/pipelines/issues/62)) ([9e5fd50](https://github.com/JonomaIT/pipelines/commit/9e5fd502678d9d682d6ec87157f9bf1318c38945))

## [2.13.5](https://github.com/JonomaIT/pipelines/compare/v2.13.4...v2.13.5) (2026-12-14)


### Bug Fixes

* **terraform-deploy:** no approval for an account with no changes ([#58](https://github.com/JonomaIT/pipelines/issues/58)) ([092e454](https://github.com/JonomaIT/pipelines/commit/092e454f637e4e01e1cfd7ab2e5a84b03b16a499))

## [2.13.4](https://github.com/JonomaIT/pipelines/compare/v2.13.3...v2.13.4) (2026-12-09)


### Bug Fixes

* **terraform-deploy:** apply only reviewed plans, fail closed when they expired ([#54](https://github.com/JonomaIT/pipelines/issues/54)) ([72a7dc1](https://github.com/JonomaIT/pipelines/commit/72a7dc1f5710c6caa81bbf40f55a0a304b87206c))

## [2.13.3](https://github.com/JonomaIT/pipelines/compare/v2.13.2...v2.13.3) (2026-11-30)


### Bug Fixes

* ignorar AWS_ACCOUNT_IDS que não seja um objeto JSON ([#50](https://github.com/JonomaIT/pipelines/issues/50)) ([157ef7c](https://github.com/JonomaIT/pipelines/commit/157ef7c9a577563e5e85e0a63bc955da64f924ed))

## [2.13.2](https://github.com/JonomaIT/pipelines/compare/v2.13.1...v2.13.2) (2026-11-30)


### Bug Fixes

* IDs de conta só por AWS_ACCOUNT_ID_&lt;CONTA&gt;, sem depender de AWS_ACCOUNT_IDS ([#48](https://github.com/JonomaIT/pipelines/issues/48)) ([6508a38](https://github.com/JonomaIT/pipelines/commit/6508a3879f94a622e7909e31619319660302dc28))

## [2.13.1](https://github.com/JonomaIT/pipelines/compare/v2.13.0...v2.13.1) (2026-11-28)


### Bug Fixes

* **dependabot-auto-merge:** log each app key SHA256 fingerprint ([#46](https://github.com/JonomaIT/pipelines/issues/46)) ([4d7904e](https://github.com/JonomaIT/pipelines/commit/4d7904e2a0a449535503774d20c29b905be6a334))

## [2.13.0](https://github.com/JonomaIT/pipelines/compare/v2.12.0...v2.13.0) (2026-11-27)


### Features

* **dependabot-auto-merge:** merge patch/minor on repos that need a review ([#43](https://github.com/JonomaIT/pipelines/issues/43)) ([01485cc](https://github.com/JonomaIT/pipelines/commit/01485cc4399cd67167505168d0cfcce99beafd29))


### Bug Fixes

* **release:** bump the self Dependabot caller with each release ([#45](https://github.com/JonomaIT/pipelines/issues/45)) ([f5c1f02](https://github.com/JonomaIT/pipelines/commit/f5c1f027d678153b9463cd9fb7d132694581504e))

## [2.12.0](https://github.com/JonomaIT/pipelines/compare/v2.11.0...v2.12.0) (2026-11-27)


### Features

* dependabot-auto-merge reusable workflow (patch and minor merge themselves, major waits) ([#40](https://github.com/JonomaIT/pipelines/issues/40)) ([8c99277](https://github.com/JonomaIT/pipelines/commit/8c992777dd7116250b838459e4472b5bf4cd93a6))

## [2.11.0](https://github.com/JonomaIT/pipelines/compare/v2.10.0...v2.11.0) (2026-11-27)


### Features

* one org variable per AWS account (AWS_ACCOUNT_ID_&lt;ACCOUNT&gt;), AWS_ACCOUNT_IDS as fallback ([#37](https://github.com/JonomaIT/pipelines/issues/37)) ([44c517e](https://github.com/JonomaIT/pipelines/commit/44c517e967c648f90b3653bc4720f33b057d4733))
