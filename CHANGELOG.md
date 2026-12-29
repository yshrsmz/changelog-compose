# Changelog

## [1.2.0](https://github.com/yshrsmz/changelog-compose/compare/changelog-compose-v1.1.0...changelog-compose-v1.2.0) (2026-12-24)


### Features

* **deps:** update composeui to v1.13.1 ([#171](https://github.com/yshrsmz/changelog-compose/issues/171)) ([d683d05](https://github.com/yshrsmz/changelog-compose/commit/d683d05598c52800394891d71c968eac6f245337))


### Bug Fixes

* **deps:** update dependency androidx.compose.material3:material3 to v1.5.0 ([#173](https://github.com/yshrsmz/changelog-compose/issues/173)) ([c4061a8](https://github.com/yshrsmz/changelog-compose/commit/c4061a8799cad8ebdbd6be3b58b90da0d535d6e2))
* **deps:** update dependency androidx.core:core to v1.20.0 ([#178](https://github.com/yshrsmz/changelog-compose/issues/178)) ([f1325cd](https://github.com/yshrsmz/changelog-compose/commit/f1325cd1cc014f81019e754511294ce75854f90d))
* **deps:** update dependency androidx.lifecycle:lifecycle-viewmodel-compose to v2.11.1 ([#166](https://github.com/yshrsmz/changelog-compose/issues/166)) ([8d90e33](https://github.com/yshrsmz/changelog-compose/commit/8d90e331567f2e185ecf5a1fe3bad9a78f0887fe))
* **deps:** update dependency io.mockk:mockk to v1.14.12 ([#155](https://github.com/yshrsmz/changelog-compose/issues/155)) ([423f3d6](https://github.com/yshrsmz/changelog-compose/commit/423f3d64413799ff7f65a98e84d20f67fc890b45))
* **deps:** update dependency io.mockk:mockk to v1.14.13 ([#172](https://github.com/yshrsmz/changelog-compose/issues/172)) ([74d5b88](https://github.com/yshrsmz/changelog-compose/commit/74d5b88a63920ae9328ee688357a6b5e8c699a72))
* **deps:** update dependency org.robolectric:robolectric to v4.18.1 ([#162](https://github.com/yshrsmz/changelog-compose/issues/162)) ([c90778f](https://github.com/yshrsmz/changelog-compose/commit/c90778f3eedecf6c3122946bff65588e154b6163))
* **deps:** update lifecycle to v2.11.1 ([#169](https://github.com/yshrsmz/changelog-compose/issues/169)) ([578f470](https://github.com/yshrsmz/changelog-compose/commit/578f47026fa859ffd1211bf2ac313f721818dd07))

## [1.1.0](https://github.com/yshrsmz/changelog-compose/compare/changelog-compose-v1.0.1...changelog-compose-v1.1.0) (2026-10-30)


### Features

* **changelog:** add ioDispatcher parameter to ChangelogContent ([#143](https://github.com/yshrsmz/changelog-compose/issues/143)) ([76a9673](https://github.com/yshrsmz/changelog-compose/commit/76a967309a76f7a3955d2c7bc06e1b45d0c10150))

## [1.0.1](https://github.com/yshrsmz/changelog-compose/compare/changelog-compose-v1.0.0...changelog-compose-v1.0.1) (2026-10-29)


### Bug Fixes

* **changelog:** parse in place in previews and screenshot tests ([#144](https://github.com/yshrsmz/changelog-compose/issues/144)) ([8ddd984](https://github.com/yshrsmz/changelog-compose/commit/8ddd9844680ee9382839415544d34c01227eb2fa))

## [1.0.0](https://github.com/yshrsmz/changelog-compose/compare/changelog-compose-v0.4.0...changelog-compose-v1.0.0) (2026-10-18)


### ⚠ BREAKING CHANGES

* **changelog:** ChangelogLabels no longer has default constructor arguments. Use ChangelogLabels.Default instead of ChangelogLabels(), and ChangelogLabels.Default.copy(...) to replace only some of the texts.

### Features

* **changelog:** require all arguments in the ChangelogLabels constructor ([#135](https://github.com/yshrsmz/changelog-compose/issues/135)) ([b2cef99](https://github.com/yshrsmz/changelog-compose/commit/b2cef996d077d2de643ade6cb6678349eb420898)), closes [#133](https://github.com/yshrsmz/changelog-compose/issues/133)


### Bug Fixes

* **changelog:** parse changelog XML off the main thread ([#134](https://github.com/yshrsmz/changelog-compose/issues/134)) ([608edba](https://github.com/yshrsmz/changelog-compose/commit/608edba2965f83944db9d3e96288aa9bf858b0ff))
* **deps:** update dependency androidx.core:core to v1.19.1 ([#126](https://github.com/yshrsmz/changelog-compose/issues/126)) ([be00d48](https://github.com/yshrsmz/changelog-compose/commit/be00d48e352c107b040b0a181f61fd081c91260f))
* **deps:** update dependency org.robolectric:robolectric to v4.17 ([#121](https://github.com/yshrsmz/changelog-compose/issues/121)) ([376248c](https://github.com/yshrsmz/changelog-compose/commit/376248c3380642ba69f3c837d2c0ac670a0f5912))
* **deps:** update kotlin to v2.4.21 ([#131](https://github.com/yshrsmz/changelog-compose/issues/131)) ([7f4563a](https://github.com/yshrsmz/changelog-compose/commit/7f4563a7d226b753c7e110bf94b5a18a279c3113))


### Documentation

* update README install version to 0.4.0 ([#119](https://github.com/yshrsmz/changelog-compose/issues/119)) ([3acf698](https://github.com/yshrsmz/changelog-compose/commit/3acf698e1a57b9bf6e50cf6483070499c06a0999))

## [0.4.0](https://github.com/yshrsmz/changelog-compose/compare/changelog-compose-v0.3.1...changelog-compose-v0.4.0) (2026-09-26)


### Features

* **changelog:** make ChangelogContent labels customizable ([#118](https://github.com/yshrsmz/changelog-compose/issues/118)) ([0b89a83](https://github.com/yshrsmz/changelog-compose/commit/0b89a8366b4965385f9d59fdf0d8b8af4cd74c29))


### Bug Fixes

* **deps:** update composeui to v1.12.0 ([#99](https://github.com/yshrsmz/changelog-compose/issues/99)) ([25a7f52](https://github.com/yshrsmz/changelog-compose/commit/25a7f52fda079c891fbd33da94741dc30440706b))
* **deps:** update composeui to v1.12.1 ([#115](https://github.com/yshrsmz/changelog-compose/issues/115)) ([373a178](https://github.com/yshrsmz/changelog-compose/commit/373a178d737b5cc8945cc11851445c19ae78cb10))
* **deps:** update kotlin to v2.4.20 ([#116](https://github.com/yshrsmz/changelog-compose/issues/116)) ([8a2a5c5](https://github.com/yshrsmz/changelog-compose/commit/8a2a5c506c611c43367214e9496c0e7e398d93a8))


### Documentation

* **openspec:** replace changelog-display placeholder Purpose ([#110](https://github.com/yshrsmz/changelog-compose/issues/110)) ([be15de1](https://github.com/yshrsmz/changelog-compose/commit/be15de149fd70f973470f2e68330a9e5fb7d500c))

## [0.3.1](https://github.com/yshrsmz/changelog-compose/compare/changelog-compose-v0.3.0...changelog-compose-v0.3.1) (2026-07-18)


### Bug Fixes

* **deps:** update composeui to v1.11.4 ([#72](https://github.com/yshrsmz/changelog-compose/issues/72)) ([5e3088b](https://github.com/yshrsmz/changelog-compose/commit/5e3088b0deeffb3fb9694ea7c0d8c1089fed74e2))
* **deps:** update dependency androidx.core:core-ktx to v1.19.0 ([#76](https://github.com/yshrsmz/changelog-compose/issues/76)) ([ee462a7](https://github.com/yshrsmz/changelog-compose/commit/ee462a7ac6b6184212321ff8714453db7c268764))
* **deps:** update dependency androidx.lifecycle:lifecycle-viewmodel-compose to v2.11.0 ([#77](https://github.com/yshrsmz/changelog-compose/issues/77)) ([ab58a33](https://github.com/yshrsmz/changelog-compose/commit/ab58a33e31059093bdcde0cd57a520cc00bb2a4e))
* **deps:** update kotlin to v2.4.0 ([#80](https://github.com/yshrsmz/changelog-compose/issues/80)) ([548d9fa](https://github.com/yshrsmz/changelog-compose/commit/548d9fa9b7629d9a8aaf940cb4474721bad835a6))
* **deps:** update kotlin to v2.4.10 ([#83](https://github.com/yshrsmz/changelog-compose/issues/83)) ([058d4d2](https://github.com/yshrsmz/changelog-compose/commit/058d4d238d2411a76f1a116a5b3272e545340046))
* **deps:** update lifecycle to v2.11.0 ([#81](https://github.com/yshrsmz/changelog-compose/issues/81)) ([1994486](https://github.com/yshrsmz/changelog-compose/commit/1994486a695465fc05b9adc6173afe397c2e5e1f))

## [0.3.0](https://github.com/yshrsmz/changelog-compose/compare/changelog-compose-v0.2.2...changelog-compose-v0.3.0) (2026-07-13)


### Features

* **changelog:** expose contentPadding in public ChangelogContent API ([#70](https://github.com/yshrsmz/changelog-compose/issues/70)) ([3bbf63b](https://github.com/yshrsmz/changelog-compose/commit/3bbf63bf8f25657ab764a36f374937649e8f0aa8))


### Bug Fixes

* **deps:** update composeui to v1.11.1 ([#53](https://github.com/yshrsmz/changelog-compose/issues/53)) ([d2e8281](https://github.com/yshrsmz/changelog-compose/commit/d2e8281928d5dd9d9168fe1797b70b1fc68986d7))
* **deps:** update composeui to v1.11.2 ([#67](https://github.com/yshrsmz/changelog-compose/issues/67)) ([32ce10f](https://github.com/yshrsmz/changelog-compose/commit/32ce10f58e764e34492f2ae94ce3a247bd8d2a95))
* **deps:** update dependency androidx.activity:activity-compose to v1.13.0 ([#59](https://github.com/yshrsmz/changelog-compose/issues/59)) ([14564a2](https://github.com/yshrsmz/changelog-compose/commit/14564a292488904c1fce8a89aad4c7f495d805f4))
* **deps:** update dependency androidx.compose.ui:ui-graphics to v1.10.1 ([#36](https://github.com/yshrsmz/changelog-compose/issues/36)) ([13edf2d](https://github.com/yshrsmz/changelog-compose/commit/13edf2d0395f8a4fa8cd4af50e5d13261a9bf48f))
* **deps:** update dependency androidx.core:core-ktx to v1.18.0 ([#60](https://github.com/yshrsmz/changelog-compose/issues/60)) ([e4f44f8](https://github.com/yshrsmz/changelog-compose/commit/e4f44f844afc907f4a9ac0e3fcb027a8b411930b))
* **deps:** update dependency io.mockk:mockk to v1.14.11 ([#68](https://github.com/yshrsmz/changelog-compose/issues/68)) ([5b31748](https://github.com/yshrsmz/changelog-compose/commit/5b31748e315beb4fa5c7b61a4720fc24a0ff2068))
* **deps:** update dependency io.mockk:mockk to v1.14.9 ([#56](https://github.com/yshrsmz/changelog-compose/issues/56)) ([66b63df](https://github.com/yshrsmz/changelog-compose/commit/66b63df8adc1ad4538c4614aa5c9ab2cf44821bd))
* **deps:** update dependency org.robolectric:robolectric to v4.16.1 ([#57](https://github.com/yshrsmz/changelog-compose/issues/57)) ([76dc713](https://github.com/yshrsmz/changelog-compose/commit/76dc71349a34a266f69310f3ea7ab67059b0719a))
* **deps:** update kotlinx-coroutines monorepo to v1.11.0 ([#61](https://github.com/yshrsmz/changelog-compose/issues/61)) ([56ed4b0](https://github.com/yshrsmz/changelog-compose/commit/56ed4b05bcffb7500f6cb5852d56bece148c419e))

## [0.2.2](https://github.com/yshrsmz/changelog-compose/compare/changelog-compose-v0.2.1...changelog-compose-v0.2.2) (2025-12-19)


### Bug Fixes

* **deps:** update composeui to v1.10.0 ([#30](https://github.com/yshrsmz/changelog-compose/issues/30)) ([45bf7c1](https://github.com/yshrsmz/changelog-compose/commit/45bf7c1abf830c3a83a9138ba52cd5fda4951a47))
* **deps:** update dependency androidx.activity:activity-compose to v1.12.0 ([#19](https://github.com/yshrsmz/changelog-compose/issues/19)) ([77b992a](https://github.com/yshrsmz/changelog-compose/commit/77b992a46660a639a9dc41324ff24184602aa1c3))
* **deps:** update dependency androidx.activity:activity-compose to v1.12.1 ([#27](https://github.com/yshrsmz/changelog-compose/issues/27)) ([06777b5](https://github.com/yshrsmz/changelog-compose/commit/06777b50f2b658dd5f97371a608a4dd25b7a2126))
* **deps:** update dependency io.mockk:mockk to v1.14.7 ([#28](https://github.com/yshrsmz/changelog-compose/issues/28)) ([94fe607](https://github.com/yshrsmz/changelog-compose/commit/94fe607ef2b5763c1f4cce796edd88a70e4727fa))


### Dependencies

* update agp to v8.13.2 ([#31](https://github.com/yshrsmz/changelog-compose/issues/31)) ([61dba5a](https://github.com/yshrsmz/changelog-compose/commit/61dba5a5442e96762895a1fde34299b898ed28a9))
* update composeui to v1.9.5 ([#18](https://github.com/yshrsmz/changelog-compose/issues/18)) ([0816533](https://github.com/yshrsmz/changelog-compose/commit/0816533850577d01257179236911b2c19e1e53b8))
* update dependency androidx.activity:activity-compose to v1.12.2 ([#33](https://github.com/yshrsmz/changelog-compose/issues/33)) ([d9c83df](https://github.com/yshrsmz/changelog-compose/commit/d9c83dfcfc48a886c3fe68b37601d9bc1b9a835a))
* update dependency androidx.lifecycle:lifecycle-viewmodel-compose to v2.10.0 ([#20](https://github.com/yshrsmz/changelog-compose/issues/20)) ([5c6cadb](https://github.com/yshrsmz/changelog-compose/commit/5c6cadbe7982ad97a70ce01d10c9db4bd2c78030))
* update kotlin monorepo to v2.3.0 ([#32](https://github.com/yshrsmz/changelog-compose/issues/32)) ([aa6b44c](https://github.com/yshrsmz/changelog-compose/commit/aa6b44cecd3d2389801e6eefea6cbd9398815b2b))
* update lifecycle to v2.10.0 ([#21](https://github.com/yshrsmz/changelog-compose/issues/21)) ([de5da9c](https://github.com/yshrsmz/changelog-compose/commit/de5da9ca827a7c6cd1dfc0ce65e6ca6a0311925f))

## [0.2.1](https://github.com/yshrsmz/changelog-compose/compare/changelog-compose-v0.2.0...changelog-compose-v0.2.1) (2025-10-30)


### Documentation

* update project documentation with latest information ([#11](https://github.com/yshrsmz/changelog-compose/issues/11)) ([ab70bf0](https://github.com/yshrsmz/changelog-compose/commit/ab70bf0dc51b5a9448f220bd2d70bfa085d55e8c))

## [0.2.0](https://github.com/yshrsmz/changelog-compose/compare/changelog-compose-v0.1.3...changelog-compose-v0.2.0) (2025-10-30)


### Features

* lower minSdk to 24 ([#3](https://github.com/yshrsmz/changelog-compose/issues/3)) ([bfd11c8](https://github.com/yshrsmz/changelog-compose/commit/bfd11c814ee2e479105ca0b07f6e345043582f1e))


### Documentation

* add comprehensive KDoc to ChangelogContent public API ([8146fac](https://github.com/yshrsmz/changelog-compose/commit/8146fac42f46d18ac2cc69a038088671ad8867a2))
