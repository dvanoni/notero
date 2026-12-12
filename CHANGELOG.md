# Changelog

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## [2.2.0](https://github.com/dvanoni/notero/compare/v2.1.0...v2.2.0) (2026-12-12)


### Features

* Support Zotero 11 ([#868](https://github.com/dvanoni/notero/issues/868)) ([459c1dc](https://github.com/dvanoni/notero/commit/459c1dc6ad4caaabe6cfe94b5ed13cdfa5ac12ef))

## [2.1.0](https://github.com/dvanoni/notero/compare/v2.0.0...v2.1.0) (2026-08-19)


### Features

* **localization:** New Crowdin translations ([#856](https://github.com/dvanoni/notero/issues/856)) ([75b7db9](https://github.com/dvanoni/notero/commit/75b7db986e021fe074db5732d66c9268af0d2875))

## [2.0.0](https://github.com/dvanoni/notero/compare/v1.2.3...v2.0.0) (2026-08-19)


### ⚠ BREAKING CHANGES

* **menus:** Requires Zotero 10. `MenuManager` is only available in Z8+, and Z10 replaces `collectionTreeRow` with `collectionTreeRows`.

### Features

* **menus:** Use Zotero 10 menu API and support "Open in Notion" ([#855](https://github.com/dvanoni/notero/issues/855)) ([a13cba3](https://github.com/dvanoni/notero/commit/a13cba3818e32eb0cc17860d167a1fe3d9cec67a))
* Save Notion web URLs instead of desktop app URLs ([#837](https://github.com/dvanoni/notero/issues/837)) ([5563590](https://github.com/dvanoni/notero/commit/556359043a4b61df5802b6650cbdbec6450bf9d4))

## [1.2.3](https://github.com/dvanoni/notero/compare/v1.2.2...v1.2.3) (2026-04-29)


### Bug Fixes

* **sync:** Support new `app.notion.com` URLs ([#825](https://github.com/dvanoni/notero/issues/825)) ([46b7d6f](https://github.com/dvanoni/notero/commit/46b7d6f502f834ebb4dfb7f8482d0da3cf4b9835)), closes [#823](https://github.com/dvanoni/notero/issues/823)

## [1.2.2](https://github.com/dvanoni/notero/compare/v1.2.1...v1.2.2) (2025-12-29)


### Bug Fixes

* **preferences:** Do not show deleted collections in sync table ([#778](https://github.com/dvanoni/notero/issues/778)) ([df5c72c](https://github.com/dvanoni/notero/commit/df5c72c4d4dd432ce9563d44cd334073c5f24804)), closes [#775](https://github.com/dvanoni/notero/issues/775)

## [1.2.1](https://github.com/dvanoni/notero/compare/v1.2.0...v1.2.1) (2025-08-07)


### Bug Fixes

* **preferences:** Fix Notion connection URL handler in Zotero 8 ([#718](https://github.com/dvanoni/notero/issues/718)) ([0502d06](https://github.com/dvanoni/notero/commit/0502d069586ca5f885e656ce87fd52ec126f91d8))

## [1.2.0](https://github.com/dvanoni/notero/compare/v1.1.0...v1.2.0) (2025-07-24)


### Features

* Support Zotero 8 ([#708](https://github.com/dvanoni/notero/issues/708)) ([dae7e78](https://github.com/dvanoni/notero/commit/dae7e785051680c2ffdec23260a64cf861c3d0ff))

## [1.1.0](https://github.com/dvanoni/notero/compare/v1.0.0...v1.1.0) (2025-05-19)


### Features

* **localization:** New Crowdin translations ([#678](https://github.com/dvanoni/notero/issues/678)) ([4def531](https://github.com/dvanoni/notero/commit/4def531aebebc688fe326ccd8396036481ff3601))
* **preferences:** Add input for pasting Notion connection token ([#676](https://github.com/dvanoni/notero/issues/676)) ([67f8672](https://github.com/dvanoni/notero/commit/67f867266964d4e7ef0a560a456cc361d48ddfb5))

## [1.0.0](https://github.com/dvanoni/notero/compare/v0.6.8...v1.0.0) (2025-01-09)


### Features

* **localization:** New Crowdin translations ([#631](https://github.com/dvanoni/notero/issues/631)) ([a04581c](https://github.com/dvanoni/notero/commit/a04581ce910627f3c5010c88b5626f1907cdbb49))
* Upgrade to Notion public integration (OAuth) ([#630](https://github.com/dvanoni/notero/issues/630)) ([83aab6e](https://github.com/dvanoni/notero/commit/83aab6ed6787c030127993f72357fbb18d26ce65))

## [0.6.8](https://github.com/dvanoni/notero/compare/v0.6.7...v0.6.8) (2025-01-04)


### Features

* Mark as compatible with Zotero 7.1 ([#628](https://github.com/dvanoni/notero/issues/628)) ([92fd2f7](https://github.com/dvanoni/notero/commit/92fd2f78f267a29067dc065571b29685f95dff23))

## [0.6.7](https://github.com/dvanoni/notero/compare/v0.6.6...v0.6.7) (2024-10-17)


### Bug Fixes

* **sync:** Do not sync note items when "sync notes" is disabled ([#608](https://github.com/dvanoni/notero/issues/608)) ([715e5a3](https://github.com/dvanoni/notero/commit/715e5a353bf3cdf075aab1ce7e9c297a7a99aa65)), closes [#509](https://github.com/dvanoni/notero/issues/509)
* **sync:** Prevent duplicate notes due to unsaved sync data ([#606](https://github.com/dvanoni/notero/issues/606)) ([cc34ad6](https://github.com/dvanoni/notero/commit/cc34ad6d74202f05186b02105b99b1c204fc8f9a))

## [0.6.6](https://github.com/dvanoni/notero/compare/v0.6.5...v0.6.6) (2024-10-16)


### Bug Fixes

* **sync:** Support changing destination Notion database ([#604](https://github.com/dvanoni/notero/issues/604)) ([95b6d3c](https://github.com/dvanoni/notero/commit/95b6d3cb528536f120cdb4e99e62f514d10a21b2)), closes [#241](https://github.com/dvanoni/notero/issues/241)

## [0.6.5](https://github.com/dvanoni/notero/compare/v0.6.4...v0.6.5) (2024-10-12)


### Features

* **localization:** New Crowdin translations ([#601](https://github.com/dvanoni/notero/issues/601)) ([d7a5603](https://github.com/dvanoni/notero/commit/d7a5603da583a9a74379a213e6845582814d86ea))


### Bug Fixes

* **sync:** Improve warning when trying to sync note item without parent ([#599](https://github.com/dvanoni/notero/issues/599)) ([086905b](https://github.com/dvanoni/notero/commit/086905bd97681f3a275f200c9abf023be983a913))

## [0.6.4](https://github.com/dvanoni/notero/compare/v0.6.3...v0.6.4) (2024-09-14)


### Features

* **localization:** New Crowdin translations ([#575](https://github.com/dvanoni/notero/issues/575)) ([5439051](https://github.com/dvanoni/notero/commit/543905131e16670e38538f24ae557b970d624ac1))
* Localize remaining error messages ([#573](https://github.com/dvanoni/notero/issues/573)) ([f9c40a2](https://github.com/dvanoni/notero/commit/f9c40a29281393d53328f27af130dc1443881798))
* Localize sync progress window ([#576](https://github.com/dvanoni/notero/issues/576)) ([13462bd](https://github.com/dvanoni/notero/commit/13462bd8fd39a3a9dac2b2fa12f8d959203d7df6))

## [0.6.3](https://github.com/dvanoni/notero/compare/v0.6.2...v0.6.3) (2024-09-11)


### Features

* Improve error messages for missing preferences ([#569](https://github.com/dvanoni/notero/issues/569)) ([86c4589](https://github.com/dvanoni/notero/commit/86c45894b98aaa1fc13ebb95de084f8109e2972c))
* Improve preferences UI ([#570](https://github.com/dvanoni/notero/issues/570)) ([ef6ff2b](https://github.com/dvanoni/notero/commit/ef6ff2be2e8d8e84fb03507c8ea6b00268c5c557))
* **localization:** New Crowdin translations ([#567](https://github.com/dvanoni/notero/issues/567)) ([d242cd4](https://github.com/dvanoni/notero/commit/d242cd45aca843c61b9893783414e13839db1bcd))
* **localization:** New Crowdin translations ([#572](https://github.com/dvanoni/notero/issues/572)) ([66423d0](https://github.com/dvanoni/notero/commit/66423d0f6e6a16a75740349fabf48a92336b0b8b))
* Log UI menu interactions and when enqueueing no items ([#549](https://github.com/dvanoni/notero/issues/549)) ([af52ebd](https://github.com/dvanoni/notero/commit/af52ebd79696070258813dedc8ee11fb510ab007))

## [0.6.2](https://github.com/dvanoni/notero/compare/v0.6.1...v0.6.2) (2024-09-01)


### Bug Fixes

* Improve performance of generating author-date page titles ([#550](https://github.com/dvanoni/notero/issues/550)) ([743b6b6](https://github.com/dvanoni/notero/commit/743b6b6cac7a2e73537a861ac3e27158ab9e5bad))

## [0.6.1](https://github.com/dvanoni/notero/compare/v0.6.0...v0.6.1) (2024-08-30)


### Features

* Improve logging ([#546](https://github.com/dvanoni/notero/issues/546)) ([44cd2b3](https://github.com/dvanoni/notero/commit/44cd2b318afb18f4a4b0902fdd67487900d6a008))

## [0.6.0](https://github.com/dvanoni/notero/compare/v0.5.17...v0.6.0) (2024-08-24)


### ⚠ BREAKING CHANGES

* Zotero 7 is required to use this and future versions of Notero

### Features

* Drop support for Zotero 6 ([#541](https://github.com/dvanoni/notero/issues/541)) ([7c05ed2](https://github.com/dvanoni/notero/commit/7c05ed2830b3be356fe2518cbd914a2ad155ba92))


### Bug Fixes

* **preferences:** Fix height of sync configs table ([#545](https://github.com/dvanoni/notero/issues/545)) ([67c1db1](https://github.com/dvanoni/notero/commit/67c1db1934207f2e9ae30f5801fb89f061cca670))

## [0.5.17](https://github.com/dvanoni/notero/compare/v0.5.16...v0.5.17) (2024-06-21)


### Features

* **notes:** Allow for synced parent blocks ([#485](https://github.com/dvanoni/notero/issues/485)) ([0b5d2d5](https://github.com/dvanoni/notero/commit/0b5d2d5a80bba900c693b6d41c4dbf7fac91a0a0))


### Bug Fixes

* **notes:** Improve handling of deleted note blocks ([#522](https://github.com/dvanoni/notero/issues/522)) ([6b04dc2](https://github.com/dvanoni/notero/commit/6b04dc2f5073362de5c8b22b8460e0b7d0619af9))

## [0.5.16](https://github.com/dvanoni/notero/compare/v0.5.15...v0.5.16) (2024-05-04)


### Bug Fixes

* Support changes to ProgressWindow API ([#502](https://github.com/dvanoni/notero/issues/502)) ([87f76a2](https://github.com/dvanoni/notero/commit/87f76a2fecb07c386bfd15c339b154934e88d8d9))

## [0.5.15](https://github.com/dvanoni/notero/compare/v0.5.14...v0.5.15) (2024-02-05)


### Bug Fixes

* Avoid creating duplicate note blocks in Notion ([#468](https://github.com/dvanoni/notero/issues/468)) ([00166c9](https://github.com/dvanoni/notero/commit/00166c9756e8c6f7145bc6ec480b0c113c9cfbce))

## [0.5.14](https://github.com/dvanoni/notero/compare/v0.5.13...v0.5.14) (2024-01-31)


### Bug Fixes

* Fix sync configs table not rendering all items until scroll ([#455](https://github.com/dvanoni/notero/issues/455)) ([10f27ba](https://github.com/dvanoni/notero/commit/10f27ba4af91a2fad4d3dffa5e466e365faf407c))
* Only convert html links if they use http or https protocol ([#459](https://github.com/dvanoni/notero/issues/459)) ([12c48d6](https://github.com/dvanoni/notero/commit/12c48d6241741b513a41562599be808a0fcf84c2))

## [0.5.13](https://github.com/dvanoni/notero/compare/v0.5.12...v0.5.13) (2024-01-28)


### Bug Fixes

* Ensure newly-added items sync even if not modified ([#453](https://github.com/dvanoni/notero/issues/453)) ([ad76ed2](https://github.com/dvanoni/notero/commit/ad76ed24cb82b3fa27c208d53a0e743e3bfca830)), closes [#269](https://github.com/dvanoni/notero/issues/269)

## [0.5.12](https://github.com/dvanoni/notero/compare/v0.5.11...v0.5.12) (2024-01-27)


### Bug Fixes

* Truncate Notion select options that exceed length limit ([#451](https://github.com/dvanoni/notero/issues/451)) ([ebcdc9d](https://github.com/dvanoni/notero/commit/ebcdc9da3b3701a85e5168ce04a9559c9382a624)), closes [#240](https://github.com/dvanoni/notero/issues/240)

## [0.5.11](https://github.com/dvanoni/notero/compare/v0.5.10...v0.5.11) (2024-01-24)


### Features

* Show title of item when failing to sync ([#448](https://github.com/dvanoni/notero/issues/448)) ([acd5c29](https://github.com/dvanoni/notero/commit/acd5c2984204568091dc325e5a74ffa88ed3fb90))

## [0.5.10](https://github.com/dvanoni/notero/compare/v0.5.9...v0.5.10) (2024-01-20)


### Bug Fixes

* Require minimum Zotero version 6.0.27 ([#446](https://github.com/dvanoni/notero/issues/446)) ([35e0669](https://github.com/dvanoni/notero/commit/35e0669850864c966dc1dd8b06539f615fb1e081))

## [0.5.9](https://github.com/dvanoni/notero/compare/v0.5.8...v0.5.9) (2024-01-15)


### Bug Fixes

* Restore preferences menu item in Zotero 7 ([#440](https://github.com/dvanoni/notero/issues/440)) ([35cf3cd](https://github.com/dvanoni/notero/commit/35cf3cdddffa0589d9209260894f1a7d8c9764fd)), closes [#432](https://github.com/dvanoni/notero/issues/432)

## [0.5.8](https://github.com/dvanoni/notero/compare/v0.5.7...v0.5.8) (2024-01-15)


### Features

* Add utility for finding duplicate Notion pages ([#433](https://github.com/dvanoni/notero/issues/433)) ([bd23e84](https://github.com/dvanoni/notero/commit/bd23e84e840ad320709ee043127d309d94fc4991))

## [0.5.7](https://github.com/dvanoni/notero/compare/v0.5.6...v0.5.7) (2024-01-01)


### Features

* Replace Notion database ID text field with selection menu ([#413](https://github.com/dvanoni/notero/issues/413)) ([b4b26b5](https://github.com/dvanoni/notero/commit/b4b26b54f5d09e9e95703c272dc2d891107a9f39)), closes [#319](https://github.com/dvanoni/notero/issues/319)

## [0.5.6](https://github.com/dvanoni/notero/compare/v0.5.5...v0.5.6) (2023-12-27)


### Bug Fixes

* Convert item URLs to format that opens web library ([#409](https://github.com/dvanoni/notero/issues/409)) ([05ac00f](https://github.com/dvanoni/notero/commit/05ac00f2b8ffc2788809a301166e5002768fb448)), closes [#172](https://github.com/dvanoni/notero/issues/172)

## [0.5.5](https://github.com/dvanoni/notero/compare/v0.5.4...v0.5.5) (2023-12-25)


### Features

* Add more properties that can be synced ([#407](https://github.com/dvanoni/notero/issues/407)) ([0783247](https://github.com/dvanoni/notero/commit/078324772f15ef3efbfe64b15d4fd99cff1125d5))

## [0.5.4](https://github.com/dvanoni/notero/compare/v0.5.3...v0.5.4) (2023-12-24)


### Bug Fixes

* Support parsing notes without container div ([#406](https://github.com/dvanoni/notero/issues/406)) ([71b5f3e](https://github.com/dvanoni/notero/commit/71b5f3e0e35e9598ede59c22db3c10a73b8211f4))

## [0.5.3](https://github.com/dvanoni/notero/compare/v0.5.2...v0.5.3) (2023-12-23)


### Features

* Add an icon! ([#405](https://github.com/dvanoni/notero/issues/405)) ([85700b2](https://github.com/dvanoni/notero/commit/85700b2d279e231bce497f5bba56803be48d2a89))

## [0.5.2](https://github.com/dvanoni/notero/compare/v0.5.1...v0.5.2) (2023-12-18)


### Bug Fixes

* Preserve whitespace when building properties ([#402](https://github.com/dvanoni/notero/issues/402)) ([f241ef6](https://github.com/dvanoni/notero/commit/f241ef66324df59965d0c4ebe3d8c8e9a9fe58cd))
* Update translations for Simplified Chinese ([#400](https://github.com/dvanoni/notero/issues/400)) ([8ba59f3](https://github.com/dvanoni/notero/commit/8ba59f31c4700def10f2acb891fb69766e6151be))

## [0.5.1](https://github.com/dvanoni/notero/compare/v0.5.0...v0.5.1) (2023-12-16)


### Features

* Support citation key property and page title format ([#397](https://github.com/dvanoni/notero/issues/397)) ([7469392](https://github.com/dvanoni/notero/commit/746939241e599054d091247d8dfd06de91c8481f))

## [0.5.0](https://github.com/dvanoni/notero/compare/v0.4.13...v0.5.0) (2023-12-13)


### Features

* Automatically sync notes ([#392](https://github.com/dvanoni/notero/issues/392)) ([df3c8d1](https://github.com/dvanoni/notero/commit/df3c8d1c6efcc29bf8a51bb4fbe4508dad5296e3))


### Bug Fixes

* Batch note block requests to comply with Notion API limits ([#393](https://github.com/dvanoni/notero/issues/393)) ([1659f3b](https://github.com/dvanoni/notero/commit/1659f3bfa49f2830ea831f41a728334d96b59657))

## [0.4.13](https://github.com/dvanoni/notero/compare/v0.4.12...v0.4.13) (2023-09-22)


### Bug Fixes

* Support Zotero window closing and reopening ([#340](https://github.com/dvanoni/notero/issues/340)) ([9d84462](https://github.com/dvanoni/notero/commit/9d844622698eb1e76f1b2d735279688df3293dc6))

## [0.4.12](https://github.com/dvanoni/notero/compare/v0.4.11...v0.4.12) (2023-09-17)


### Features

* Support inline math expressions in notes ([#334](https://github.com/dvanoni/notero/issues/334)) ([9e864a8](https://github.com/dvanoni/notero/commit/9e864a805ad6bd93dc58976d9b695bc40693e099))

## [0.4.11](https://github.com/dvanoni/notero/compare/v0.4.10...v0.4.11) (2023-08-15)


### Bug Fixes

* Downgrade `core-js` to v3.31.1 to fix issue with `use strict` ([#317](https://github.com/dvanoni/notero/issues/317)) ([c525841](https://github.com/dvanoni/notero/commit/c525841b024e182f7778fd81dc8d2305a513989f))

## [0.4.10](https://github.com/dvanoni/notero/compare/v0.4.9...v0.4.10) (2023-08-14)


### Features

* Support note highlight colors other than Zotero's ([#312](https://github.com/dvanoni/notero/issues/312)) ([af4d8fa](https://github.com/dvanoni/notero/commit/af4d8fa196fcd225dfb6750d84fc74336484c9a5))

## [0.4.9](https://github.com/dvanoni/notero/compare/v0.4.8...v0.4.9) (2023-07-31)


### Features

* Enable support for Zotero 7 ([#305](https://github.com/dvanoni/notero/issues/305)) ([da2779c](https://github.com/dvanoni/notero/commit/da2779cb85c2a92d5421dca26b3a81b61707294e))
* Localize Zotero 7 preference pane using Fluent ([#304](https://github.com/dvanoni/notero/issues/304)) ([2ab1715](https://github.com/dvanoni/notero/commit/2ab17156245fff8b3d6daa8e9f2d63b059e09846))

## [0.4.8](https://github.com/dvanoni/notero/compare/v0.4.7...v0.4.8) (2023-07-27)


### Features

* Add experimental support for syncing notes ([#290](https://github.com/dvanoni/notero/issues/290)) ([bb69ecb](https://github.com/dvanoni/notero/commit/bb69ecb834a85ee7672300714f37b7ae55b927a3))


### Bug Fixes

* Make timer functions work in both Zotero 6 and 7 ([#286](https://github.com/dvanoni/notero/issues/286)) ([9377ebf](https://github.com/dvanoni/notero/commit/9377ebf7576f3d500f2aff2809e0ea6e9677012f))

## [0.4.7](https://github.com/dvanoni/notero/compare/v0.4.6...v0.4.7) (2023-06-18)


### Features

* Sync date added ([#274](https://github.com/dvanoni/notero/issues/274)) ([c114b41](https://github.com/dvanoni/notero/commit/c114b412424b8db70ed5c349da35c5c90e710b1d))


### Bug Fixes

* Sync top-level items from context menu ([#226](https://github.com/dvanoni/notero/issues/226)) ([6b7ed9b](https://github.com/dvanoni/notero/commit/6b7ed9bff8f19aee5b9e257e5b035d46e99e54a9))

## [0.4.6](https://github.com/dvanoni/notero/compare/v0.4.5...v0.4.6) (2023-02-02)


### Features

* Use `VirtualizedTable` for collection sync preferences ([#223](https://github.com/dvanoni/notero/issues/223)) ([acb58f9](https://github.com/dvanoni/notero/commit/acb58f90d03692f3fceb7b56e70baa4646a5191e))

## [0.4.5](https://github.com/dvanoni/notero/compare/v0.4.4...v0.4.5) (2023-01-20)


### Bug Fixes

* Load default preferences upon plugin install or enable ([#215](https://github.com/dvanoni/notero/issues/215)) ([812b019](https://github.com/dvanoni/notero/commit/812b0199d36ec5c9b134030b9887bf1b26c83dba))

## [0.4.4](https://github.com/dvanoni/notero/compare/v0.4.3...v0.4.4) (2023-01-02)


### Features

* Add sync button to context menus ([#210](https://github.com/dvanoni/notero/issues/210)) ([5b7625b](https://github.com/dvanoni/notero/commit/5b7625ba269abe4db64d19b964fd0b1a3aad9c8b))

## [0.4.3](https://github.com/dvanoni/notero/compare/v0.4.2...v0.4.3) (2022-12-26)


### Features

* Sync `Collections` property to Notion ([#194](https://github.com/dvanoni/notero/issues/194)) ([d85bd5f](https://github.com/dvanoni/notero/commit/d85bd5fc1d3686867b4694e49cd17ff873a40faf))
* Sync items when collections or tags are modified ([#204](https://github.com/dvanoni/notero/issues/204)) ([a6cd503](https://github.com/dvanoni/notero/commit/a6cd503b7fa81380fedadc9803232f9040beac79))

## [0.4.2](https://github.com/dvanoni/notero/compare/v0.4.1...v0.4.2) (2022-12-24)


### Features

* Add note to Notion link attachment ([#190](https://github.com/dvanoni/notero/issues/190)) ([8737dde](https://github.com/dvanoni/notero/commit/8737ddea6d019656ddfe9bb8434d345ee5382295))


### Bug Fixes

* Show error when "read content" capability is missing ([#197](https://github.com/dvanoni/notero/issues/197)) ([6c4d5aa](https://github.com/dvanoni/notero/commit/6c4d5aab8c646fb3646fac0eedc43899eb49aac7))

## [0.4.1](https://github.com/dvanoni/notero/compare/v0.4.0...v0.4.1) (2022-12-13)


### Features

* Update to a bootstrapped plugin ([#187](https://github.com/dvanoni/notero/issues/187)) ([ad58fd0](https://github.com/dvanoni/notero/commit/ad58fd0c226e8b5cd67c5cc63fb34bd06f7d850c))

## [0.4.0](https://github.com/dvanoni/notero/compare/v0.3.5...v0.4.0) (2022-11-16)


### ⚠ BREAKING CHANGES

* Previously, Notion page titles were generated using an APA in-text
citation which includes parentheses around the author and date. The
new default title format is similar except it omits the parentheses.

### Features

* Add support for Zotero's Short Title field ([#170](https://github.com/dvanoni/notero/issues/170)) ([2736280](https://github.com/dvanoni/notero/commit/2736280e549d10866af7ae3ff00debebefdbed7c))
* Enable customization of field to use as Notion page title ([#101](https://github.com/dvanoni/notero/issues/101)) ([b34119f](https://github.com/dvanoni/notero/commit/b34119fe1dbbefd2056ac49f04d04a8c8b853f11))

## [0.3.5](https://github.com/dvanoni/notero/compare/v0.3.4...v0.3.5) (2022-05-22)


### Features

* Add support for Zotero's Date property ([#77](https://github.com/dvanoni/notero/issues/77)) ([ce404dd](https://github.com/dvanoni/notero/commit/ce404dd7020ef8a386e55c86e84782afb037ce5f))

## [0.3.4](https://github.com/dvanoni/notero/compare/v0.3.3...v0.3.4) (2022-05-10)

## [0.3.3](https://github.com/dvanoni/notero/compare/v0.3.2...v0.3.3) (2022-03-26)


### Features

* Add Simplified Chinese support ([#54](https://github.com/dvanoni/notero/issues/54)) ([efe1f3d](https://github.com/dvanoni/notero/commit/efe1f3de3d54caba46d31f6a8d71363084f144b6))

## [0.3.2](https://github.com/dvanoni/notero/compare/v0.3.1...v0.3.2) (2022-02-07)


### Features

* Support installation in Zotero 6 ([#42](https://github.com/dvanoni/notero/issues/42)) ([ee5f937](https://github.com/dvanoni/notero/commit/ee5f937c71da0095ae1331bf0e6cc1dca0e068dd))

## [0.3.1](https://github.com/dvanoni/notero/compare/v0.3.0...v0.3.1) (2022-01-22)


### Features

* Sync abstracts to Notion ([#35](https://github.com/dvanoni/notero/issues/35)) ([7d2a55f](https://github.com/dvanoni/notero/commit/7d2a55fb195d2c002ac9dbcc85ae5edea651e132))

## [0.3.0](https://github.com/dvanoni/notero/compare/v0.2.2...v0.3.0) (2022-01-21)


### Features

* Allow selection of multiple collections to sync in preferences ([ff847f8](https://github.com/dvanoni/notero/commit/ff847f81c701da929bdea9e78e8a722d5f1fd097))
* Migrate preferences from single collection to multiple ([4b5f36e](https://github.com/dvanoni/notero/commit/4b5f36eda200f7db371f3db7f742522f927010fc))
* Monitor and sync from multiple collections and subcollections ([5baf7ab](https://github.com/dvanoni/notero/commit/5baf7ab30513e84c493bbb6e81076bb5151f12dd))
* Show error messages in progress window instead of alert ([6addf64](https://github.com/dvanoni/notero/commit/6addf6419ba633638e91f3b7a1621474f498fd8a))


### Bug Fixes

* Do not sync items when deleted ([fef2e5e](https://github.com/dvanoni/notero/commit/fef2e5ea387678e23e46544228f2c4c0b8c9da51))
* Ensure Notion select options do not contain commas ([88d07a7](https://github.com/dvanoni/notero/commit/88d07a7f8ebf83ee1521583d65c0ac8a7770d722))
* Prevent extra syncing and duplicates using a debounced queue ([8cb5730](https://github.com/dvanoni/notero/commit/8cb5730707c6932eb2c2af5e12c3f08fe8235091))

## [0.2.2](https://github.com/dvanoni/notero/compare/v0.2.1...v0.2.2) (2022-01-08)


### Features

* Use less obtrusive progress window in bottom corner ([2c6810d](https://github.com/dvanoni/notero/commit/2c6810dd103f2a65856fc72f8ea104b510c950d0))

## [0.2.1](https://github.com/dvanoni/notero/compare/v0.2.0...v0.2.1) (2021-12-31)


### Features

* Sync editors separately from authors ([f3d9bf3](https://github.com/dvanoni/notero/commit/f3d9bf34157c5ef203190a9a70af5d441f82a2f1))
* Sync file path of best attachment to Notion ([8e15d25](https://github.com/dvanoni/notero/commit/8e15d25883b234c092988cd5b657127f3a0dc80f))
* Sync Zotero tags to Notion ([3c9b72d](https://github.com/dvanoni/notero/commit/3c9b72d89f5bad3f45157bd3599de3f93de3eb84))


### Bug Fixes

* Correctly format author names that don't have separate first/last ([c6722ae](https://github.com/dvanoni/notero/commit/c6722ae2a07cedfe19e830a9404ad9dc78612402))
* Create new Notion page if previous page is not found ([0028d88](https://github.com/dvanoni/notero/commit/0028d884326b9c065aba2d3a3c13dcb8f4fbe9f1))
* Ensure item is regular item before syncing ([7c4f703](https://github.com/dvanoni/notero/commit/7c4f7038677980fe465ee51c76e4ccc419175af0))

## [0.2.0](https://github.com/dvanoni/notero/compare/v0.1.3...v0.2.0) (2021-12-28)


### Features

* Add option to sync items when modified ([8eac0d8](https://github.com/dvanoni/notero/commit/8eac0d8c33ba6b7a7bce8bec55f928b81a88964c))
* Only save a single Notion link attachment to each item ([ca556b4](https://github.com/dvanoni/notero/commit/ca556b4103ecca3cbd02a14ba81eb13ec1f13d0c))
* Update existing Notion pages instead of creating duplicate pages ([f45ee94](https://github.com/dvanoni/notero/commit/f45ee94d905dc2267e331bbde4b574ae88a775b9))

## [0.1.3](https://github.com/dvanoni/notero/compare/v0.1.2...v0.1.3) (2021-12-27)


### Features

* Only save properties that actually exist in the database ([1cd3c59](https://github.com/dvanoni/notero/commit/1cd3c5922fca624115f3dcc2996558280d79e94e))


### Bug Fixes

* Ensure errors are logged regardless of if they have a stack ([121e6dd](https://github.com/dvanoni/notero/commit/121e6dd133488cf9c79b552dfc42d41501ce8462))

## [0.1.2](https://github.com/dvanoni/notero/compare/v0.1.1...v0.1.2) (2021-10-07)

## [0.1.1](https://github.com/dvanoni/notero/compare/v0.1.0...v0.1.1) (2021-09-27)

## 0.1.0 (2021-09-27)
