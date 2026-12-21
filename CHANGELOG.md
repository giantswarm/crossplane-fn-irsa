# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Default `composition.setRegionOnCloudFrontAndRoute53` to `false`, since every management cluster runs upbound-provider-aws-cloudfront and -route53 on v2. Set it to `true` only where these providers still run on v1.
- Compose `Bucket`, `BucketOwnershipControls`, `Certificate` and `Record` at `v1beta2`, since the Upbound AWS providers v2 deprecate `v1beta1` for these kinds. `BucketOwnershipControls` takes `rule` as an object in `v1beta2`.

## [0.5.0] - 2026-12-17

### Added

- Add `composition.setRegionOnCloudFrontAndRoute53` (default `true`). Set it to `false` to leave `spec.forProvider.region` out of the CloudFront and Route53 resources, which the Upbound AWS providers v2 no longer have.

### Changed

- This release aggregates all changes from release candidate 0.5.0-rc.1.

### Fixed

- Keep `status.s3Keys` when the `<cluster>-sa` secret is missing (e.g. after `clusterctl move`), so `keys.json` is no longer deleted from the OIDC bucket.

## [0.5.0-rc.1] - 2026-12-17

### Added

- Add `composition.setRegionOnCloudFrontAndRoute53` (default `true`). Set it to `false` to leave `spec.forProvider.region` out of the CloudFront and Route53 resources, which the Upbound AWS providers v2 no longer have.

### Fixed

- Keep `status.s3Keys` when the `<cluster>-sa` secret is missing (e.g. after `clusterctl move`), so `keys.json` is no longer deleted from the OIDC bucket.

## [0.4.0] - 2026-11-10

### Changed

- This release aggregates all changes from release candidate 0.4.0-rc.1.

### Fixed

- Set `etag` (MD5 of the decoded content) and `serverSideEncryption: AES256` on the IRSA `BucketObject`s.

## [0.4.0-rc.1] - 2026-11-06

### Fixed

- Set `etag` (MD5 of the decoded content) and `serverSideEncryption: AES256` on the IRSA `BucketObject`s.
- Fix broken Crossplane documentation link in the README.

## [0.3.2] - 2026-10-14

### Fixed

- Never write `keys.json` or `.well-known/openid-configuration` to S3 empty. Both `BucketObject`s were rendered unconditionally, so a cycle where `status.s3Keys` / `status.s3Discovery` was not yet set created a zero-byte object. The provider late-inits `atProvider` from spec, so it then reported `Synced=True`/`Ready=True` forever and never re-uploaded, breaking every IRSA workload with `InvalidIdentityToken`. Both objects are now rendered only once their content exists.
- KCL reads `s3Keys` and `s3Discovery` from `dxr` before falling back to `oxr`, so the content lands in the same reconciliation cycle the discovery function generates it in instead of one cycle later.
- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.

## [0.3.1] - 2026-07-21

### Fixed

- Avoid tagging S3 bucket objects since they are restricted to 10 tags and they are not actively used (this fix got lost in the Helm packaging migration, re-applying the fix now)

## [0.3.0] - 2026-05-05

### Added

- Adopt pre-existing CloudFront Origin Access Identity by reading it from the matched distribution's S3 origin.
- Adopt pre-existing ACM certificate by matching `DomainName == irsa.<domain>` in `us-east-1`, preferring `ISSUED` on ties.
- New XRD status fields `status.importResources.cloudfrontOaiId` and `status.importResources.certificateArn`.

### Changed

- Cleanup manifests after Helm migration

### Fixed

- Paginate `ListDistributions` when discovering the CloudFront distribution, so accounts with more than 100 distributions still match the IRSA one.
- Fix OAI adoption: KCL now reads `cloudfrontOaiId` and `certificateArn` from `dxr` (desired composite, set by the discovery function in the same reconciliation cycle) before falling back to `oxr`, so adoption works on the first reconciliation instead of requiring a second cycle.
- Skip the ACM validation record and apex IRSA CNAME on reconciliation cycles where their target value isn't populated yet. Previously the composition emitted `spec.forProvider.records: [None]` while waiting for the ACM cert's `domainValidationOptions` or the CloudFront distribution's `domainName`, which fails OpenAPI validation (`associative list … has an element that's an explicit null`) and made function-kcl return a fatal error — blocking every other resource in the pipeline from being applied. Both records are now appended only once their dependencies are populated.

## [0.2.0] - 2026-04-29

## [0.1.0] - 2026-04-22

### Changed

- Move Crossplane manifests (Function, XRD, Composition, RuntimeConfig) into Helm chart with configurable values.
- Add default tags to all resources
- Fetch all hosted zones in case of pagination
- Add sourceHash to detect drift serverside
- Sync workflows
- Use proper versioning when pushing the Crossplane function image

[Unreleased]: https://github.com/giantswarm/crossplane-fn-irsa/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/giantswarm/crossplane-fn-irsa/compare/v0.5.0-rc.1...v0.5.0
[0.5.0-rc.1]: https://github.com/giantswarm/crossplane-fn-irsa/compare/v0.4.0...v0.5.0-rc.1
[0.4.0]: https://github.com/giantswarm/crossplane-fn-irsa/compare/v0.4.0-rc.1...v0.4.0
[0.4.0-rc.1]: https://github.com/giantswarm/crossplane-fn-irsa/compare/v0.3.2...v0.4.0-rc.1
[0.3.2]: https://github.com/giantswarm/crossplane-fn-irsa/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/giantswarm/crossplane-fn-irsa/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/giantswarm/crossplane-fn-irsa/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/crossplane-fn-irsa/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/giantswarm/crossplane-fn-irsa/releases/tag/v0.1.0
