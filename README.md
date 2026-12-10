# Encypher Provenance: managed WordPress releases

Public GPL plugin distributions for managed hosting, including WordPress VIP.
The source development repository and its private review records are not mirrored here.

## v2.6.7

- Download: [GitHub release](https://github.com/encypherai/encypher-wordpress-plugin-releases/releases/tag/v2.6.7).
- Installable artifact: `encypher-provenance-2.6.7-managed.zip`.
- Checksum sidecar: `encypher-provenance-2.6.7-managed.zip.sha256`.
- SHA-256: `c4276d3e963f4fef6f34ce9b436cdcdaf2a24015decc0925a793215bc0b7d1e7`.
- Source: `encypherai/encypher-wordpress-plugin`, merged publication PR #11 commit `0ffeb830c6193f47fce3b194671b2577098428f8`, including the load-once guard from PR #9 and version bump from PR #10.
- The private source repository's `v2.6.7` tag points to that exact merged commit. This public repository's `v2.6.7` tag points to this handoff record, not to private source history.
- The managed ZIP contains GPL runtime source and `LICENSE`. Managed mode is enabled, `Update URI` is `false`, and the self-hosted updater, private review records and development tooling are excluded.
- Both repositories use immutable releases and protected version tags. Existing versions and assets are not replaced.

### Short changelog

- Define `VIP_ENCYPHER_PROVENANCE_LOADED` before other plugin constants or class loading, and return immediately when it is already defined. Site-installed and VIP bundled copies can coexist without declaring the plugin classes twice.
- Retain the 2.6.6 manifest-v2 configuration, signing and reader verification behavior. Existing credentials and settings are unchanged; no migration is required.
- Finalize the packaged changelog, upgrade notice and managed release documentation.

Public media checks stay off until an administrator separately enables them.

This is an acceptance-testing handoff. Publication does not establish WordPress VIP acceptance, Integration Center listing or production deployment, and does not update VIP's pinned version automatically. The direct-download update feed and WordPress.org distribution are unchanged.

## Previous release: v2.6.6

- Download: [GitHub release](https://github.com/encypherai/encypher-wordpress-plugin-releases/releases/tag/v2.6.6).
- Installable artifact: `encypher-provenance-2.6.6-managed.zip`.
- Checksum sidecar: `encypher-provenance-2.6.6-managed.zip.sha256`.
- SHA-256: `f2e37685e483cdd1f8001f47ded9b09ebbe399eaabdce95d608d9c2f127a79cc`.
- Source: `encypherai/encypher-wordpress-plugin`, merged documentation PR #8 commit `5eca37d6ce34afcee9a78a55926203ad893c24cc`, including the runtime fixes from PR #7.
- The private source repository's `v2.6.6` tag points to that exact merged commit. This public repository's `v2.6.6` tag points to this handoff record, not to the private source commit or its history.
- The managed ZIP contains GPL runtime source and `LICENSE`. Managed mode is enabled, `Update URI` is `false`, and the self-hosted updater, private review records and development tooling are excluded.
- Both repositories use immutable releases and protected version tags. Existing versions and assets are not replaced.

### Short changelog

- Upgrade the VIP handoff manifest to version 2. Configuration requires the API key and organization ID; the production API endpoint remains the default.
- Keep browser activation redirects out of WP-CLI so admin-context plugin commands complete instead of silently exiting before doing their work.
- Remove the completed publication-outcome migration marker during uninstall.
- Finalize the packaged changelog, upgrade notice, managed-install instructions and release status.

The existing public-media consent and reader verification behavior remain unchanged. Public media checks stay off until an administrator enables their separate control.

This is an acceptance-testing handoff. Publication does not establish WordPress VIP acceptance, Integration Center listing or production deployment, and does not update VIP's pinned version automatically.

## Previous release: v2.6.5

- Download: [GitHub release](https://github.com/encypherai/encypher-wordpress-plugin-releases/releases/tag/v2.6.5).
- Installable artifact: `encypher-provenance-2.6.5-managed.zip`.
- Checksum sidecar: `encypher-provenance-2.6.5-managed.zip.sha256`.
- SHA-256: `c821c6f39ed64c9d93480f5198581bafc60b61dbd1cb1bbb9ebcf10adf4103a7`.
- Source: `encypherai/encypher-wordpress-plugin`, merged PR #6 commit `f90f99a6f3ab39c110176b01a943337050bb7af2`.
- The source repository's `v2.6.5` tag points to that exact merged commit. This public repository's `v2.6.5` tag points to this release handoff record, not to the private source commit.
- The managed ZIP contains the GPL runtime source and `LICENSE`. It excludes private review records, development tooling and the self-hosted update provider. Managed mode is enabled and `Update URI` is `false`.
- Release immutability is enabled. An active tag ruleset blocks updating or deleting `v*` tags without bypass actors. Tags and published assets are never reused or replaced.

### Short changelog

- Preserve active worker claims during Retry and reconnect; keep expired and unclaimed jobs recoverable.
- Require permission to edit the specific post before an ambient save refreshes the queued signing actor.
- Cache deterministic media failures for one hour without Retry, and transient failures for five minutes with Retry.
- Include the reviewed 2.6.5 editor recovery, bounded signing, credential binding, explicit public-media consent and reader verification display changes.
- Pin CI runners to Ubuntu 24.04 for the locked Playwright version. The approved source tree passed the required full CI gate.

This is an acceptance-testing handoff, not evidence that WordPress VIP acceptance testing, Integration Center listing or a production deployment has completed.

## Verifying the download

Download the ZIP and sidecar to the same directory, then run:

```sh
sha256sum --check encypher-provenance-2.6.7-managed.zip.sha256
```

## API key validation

New keys under the current issuance defaults are case-sensitive `ency_` followed by 43 URL-safe characters (`A-Z`, `a-z`, `0-9`, `_`, `-`): 48 characters total. This is a description of the current default, not a universal credential contract.

Managed configuration accepts a nonempty opaque credential up to 4096 bytes, with no bytes `0x00-0x20` or `0x7f`. Do not impose the current prefix or fixed length as a hard acceptance gate: supported legacy credentials and configurable issuance may differ. Format validation does not prove that a key is active, unexpired or authorized for signing.

## Future releases

Each version receives a new immutable tag and release, an installable managed ZIP, a matching SHA-256 sidecar and a short changelog identifying the source revision. Notify WordPress VIP with the release link and changelog. VIP pins the Integration Center version; publishing a GitHub release does not update that pin automatically.
