## [2.0.0](https://github.com/wmfs/asl-choice-processor/compare/v1.26.0...v2.0.0) (2026-11-30)

### ⚠ BREAKING CHANGES

* Choice definitions are now validated when the processor is
created and invalid ones throw ChoiceDefinitionError (unknown or multiple
operators, wrong comparison value types such as StringEquals: null or
NumericEquals: "5", non-boolean Is* values, missing Next). Comparisons no
longer coerce types, so values of the wrong type fall through to Default.

### New Feature(s) :rocket:

* [sc-34536] asl-choice-processor: fill States Language Choice rule gaps and fix comparison bugs ([#396](https://github.com/wmfs/asl-choice-processor/issues/396)) ([5153a70](https://github.com/wmfs/asl-choice-processor/commit/5153a7056ce5478e75e6acd251bd8329e76a0495))

### CICD Configuration Changes :construction_worker:

* add tymly-ci commit check [sc-34622] ([1ca2047](https://github.com/wmfs/asl-choice-processor/commit/1ca2047507509c5316796247f94b2b1b6cbd743f))
* use wmfs/tymly-ci@1 [sc-34622] ([#398](https://github.com/wmfs/asl-choice-processor/issues/398)) ([de8df00](https://github.com/wmfs/asl-choice-processor/commit/de8df0052271f48ba2c054d13650f78096bdff07))

## [1.26.0](https://github.com/wmfs/asl-choice-processor/compare/v1.25.1...v1.26.0) (2026-10-30)

### Build system dependencies :hammer:

* **deps-dev:** fix conventionalcommit versions [sc-34125] ([ad01cbc](https://github.com/wmfs/asl-choice-processor/commit/ad01cbc562209cac0fbf24997b4c7366a53914f5))
* **deps-dev:** update dependency conventional-changelog-conventionalcommits to v10.4.0 ([#388](https://github.com/wmfs/asl-choice-processor/issues/388)) ([3fddaad](https://github.com/wmfs/asl-choice-processor/commit/3fddaadfa290104c63d7a43f86d3606ff5d51d83))
* **deps-dev:** update dependency conventional-changelog-conventionalcommits to v10.4.1 ([#393](https://github.com/wmfs/asl-choice-processor/issues/393)) ([c00652f](https://github.com/wmfs/asl-choice-processor/commit/c00652ffb2fb0e9320f5e8e385694e19b7883945))
* **deps-dev:** update dependency mocha to v12 ([#389](https://github.com/wmfs/asl-choice-processor/issues/389)) ([0345292](https://github.com/wmfs/asl-choice-processor/commit/0345292412a9d2f38170b6ca209e6e5266789d6c))
* **deps-dev:** update dependency mocha to v12.0.1 ([#390](https://github.com/wmfs/asl-choice-processor/issues/390)) ([709a574](https://github.com/wmfs/asl-choice-processor/commit/709a5743b9a0532e0452fdc8ac1900f6bbd43f8e))
* **deps-dev:** update dependency mocha to v12.0.2 ([#391](https://github.com/wmfs/asl-choice-processor/issues/391)) ([b353f00](https://github.com/wmfs/asl-choice-processor/commit/b353f00e7a1563ab3334ecf2b8d2968bd45e6298))
* **deps-dev:** update dependency mocha to v12.0.3 ([#392](https://github.com/wmfs/asl-choice-processor/issues/392)) ([b0ae817](https://github.com/wmfs/asl-choice-processor/commit/b0ae81761291b3f8a51fe2c8997d4280499f1c98))
* **deps:** update dependency jsonpath to v1.3.0 [security] ([#362](https://github.com/wmfs/asl-choice-processor/issues/362)) ([b0cfa07](https://github.com/wmfs/asl-choice-processor/commit/b0cfa0724a0eee6239fe14cde4372a1fa44b8889))
* **deps:** update dependency lodash to v4.18.1 [security] ([#358](https://github.com/wmfs/asl-choice-processor/issues/358)) ([e611945](https://github.com/wmfs/asl-choice-processor/commit/e611945041527a3e1ed3ebbb589ef1c77756dbe4))

### CICD Configuration Changes :construction_worker:

* use github-app-token orb for release token [sc-34101] ([#394](https://github.com/wmfs/asl-choice-processor/issues/394)) ([f9416a2](https://github.com/wmfs/asl-choice-processor/commit/f9416a2e2639ba6edad7ade01211cabc780afff8))
* use shared renovate preset [sc-34117] ([#395](https://github.com/wmfs/asl-choice-processor/issues/395)) ([56c1093](https://github.com/wmfs/asl-choice-processor/commit/56c1093ec40cf84aebab536db647d6df34a907af))

## [1.25.1](https://github.com/wmfs/asl-choice-processor/compare/v1.25.0...v1.25.1) (2026-08-13)

## [1.25.0](https://github.com/wmfs/asl-choice-processor/compare/v1.24.1...v1.25.0) (2025-10-21)

### Build system dependencies :hammer:

* **deps-dev:** [sc-29160] Resolve issue with semantic-release changelog notes ([#325](https://github.com/wmfs/asl-choice-processor/issues/325)) ([3551060](https://github.com/wmfs/asl-choice-processor/commit/3551060518a7f510b0f59d661a0187888c2c5470))
* **deps-dev:** update dependency @semantic-release/release-notes-generator to v14.1.0 ([#345](https://github.com/wmfs/asl-choice-processor/issues/345)) ([d037079](https://github.com/wmfs/asl-choice-processor/commit/d037079da37565d927c89b38b12a9015819d0941))
* **deps-dev:** update dependency chai to v4.4.0 ([c3621a1](https://github.com/wmfs/asl-choice-processor/commit/c3621a138fc03a76c05dd6540f48d28f362ee359))
* **deps-dev:** update dependency chai to v4.4.1 ([81e1688](https://github.com/wmfs/asl-choice-processor/commit/81e1688b7c2354e0e81203d638fe30fd1b5c71f8))
* **deps-dev:** update dependency chai to v4.5.0 ([f741667](https://github.com/wmfs/asl-choice-processor/commit/f7416677ab2a84a9132eeced9584684f714e4b2c))
* **deps-dev:** update dependency chai to v6 ([#343](https://github.com/wmfs/asl-choice-processor/issues/343)) ([4e6f88f](https://github.com/wmfs/asl-choice-processor/commit/4e6f88feb3395d034be4a77d2ec99a485ed9c8e0))
* **deps-dev:** update dependency chai to v6.2.0 ([#348](https://github.com/wmfs/asl-choice-processor/issues/348)) ([41c070e](https://github.com/wmfs/asl-choice-processor/commit/41c070e858469eff3ee5c46ec8ca1779b4ba0a06))
* **deps-dev:** update dependency conventional-changelog-conventionalcommits to v9 ([#334](https://github.com/wmfs/asl-choice-processor/issues/334)) ([fb643c7](https://github.com/wmfs/asl-choice-processor/commit/fb643c7a1b8007500a1fd68dc709e7432b1715cd))
* **deps-dev:** update dependency conventional-changelog-conventionalcommits to v9.1.0 ([#341](https://github.com/wmfs/asl-choice-processor/issues/341)) ([1f5f985](https://github.com/wmfs/asl-choice-processor/commit/1f5f98590eeca2fdc98038ca1521660eefdfc845))
* **deps-dev:** update dependency mocha to v10.3.0 ([6a95b33](https://github.com/wmfs/asl-choice-processor/commit/6a95b3383e13db9b66d296d712ae2e2ac696a0ed))
* **deps-dev:** update dependency mocha to v10.4.0 ([c9736f9](https://github.com/wmfs/asl-choice-processor/commit/c9736f9c25c27693b177d72cc1f07c2a24686364))
* **deps-dev:** update dependency mocha to v10.5.0 ([e935035](https://github.com/wmfs/asl-choice-processor/commit/e9350355475f998d7e2241ded5ed6ba23252be41))
* **deps-dev:** update dependency mocha to v10.5.1 ([c504403](https://github.com/wmfs/asl-choice-processor/commit/c5044039f85a37ac54d8382aeb3585629ab681af))
* **deps-dev:** update dependency mocha to v10.5.2 ([a8fe0dc](https://github.com/wmfs/asl-choice-processor/commit/a8fe0dc0e420ba99f9c40ca6b68b2a03a53633f6))
* **deps-dev:** update dependency mocha to v10.6.0 ([d526fa7](https://github.com/wmfs/asl-choice-processor/commit/d526fa77a1354fb86c41db31f9b2b42c8bafa8cb))
* **deps-dev:** update dependency mocha to v10.7.0 ([9c12436](https://github.com/wmfs/asl-choice-processor/commit/9c12436512b0c8f8a0ba912eeec27c6548762a2a))
* **deps-dev:** update dependency mocha to v10.7.3 ([3498c18](https://github.com/wmfs/asl-choice-processor/commit/3498c185dab01ea3cd98faefcdb72c3d898cbac9))
* **deps-dev:** update dependency mocha to v10.8.1 ([93793f1](https://github.com/wmfs/asl-choice-processor/commit/93793f12a7b9b31209310733b0818cb03850e688))
* **deps-dev:** update dependency mocha to v10.8.2 ([b7d525a](https://github.com/wmfs/asl-choice-processor/commit/b7d525a8d183ba50ab9bd49a75ec2d1c75c5dbd3))
* **deps-dev:** update dependency mocha to v11 ([#323](https://github.com/wmfs/asl-choice-processor/issues/323)) ([ee91ee5](https://github.com/wmfs/asl-choice-processor/commit/ee91ee5f7fea60ff18cc691af1405a7a72a598af))
* **deps-dev:** update dependency mocha to v11.1.0 ([#326](https://github.com/wmfs/asl-choice-processor/issues/326)) ([7b0bfe5](https://github.com/wmfs/asl-choice-processor/commit/7b0bfe542155be8f5fb816e32b3b5c3cf8d26e9b))
* **deps-dev:** update dependency mocha to v11.2.2 ([#330](https://github.com/wmfs/asl-choice-processor/issues/330)) ([4d023fc](https://github.com/wmfs/asl-choice-processor/commit/4d023fcff8542d723f96f309e969d62160ae295f))
* **deps-dev:** update dependency mocha to v11.3.0 ([#332](https://github.com/wmfs/asl-choice-processor/issues/332)) ([6f64940](https://github.com/wmfs/asl-choice-processor/commit/6f6494020cc0122787d609be4f944901b4ebc29b))
* **deps-dev:** update dependency mocha to v11.4.0 ([#333](https://github.com/wmfs/asl-choice-processor/issues/333)) ([0e046b7](https://github.com/wmfs/asl-choice-processor/commit/0e046b79829b427f9cbd7fa59f5fc2d61549fdab))
* **deps-dev:** update dependency mocha to v11.5.0 ([#336](https://github.com/wmfs/asl-choice-processor/issues/336)) ([9580f74](https://github.com/wmfs/asl-choice-processor/commit/9580f74663991b6b7b4c5bfa6db15edf0fcf7f78))
* **deps-dev:** update dependency mocha to v11.6.0 ([#337](https://github.com/wmfs/asl-choice-processor/issues/337)) ([f20dcdc](https://github.com/wmfs/asl-choice-processor/commit/f20dcdc01e9e2ac427d9f228589d5da6876b2868))
* **deps-dev:** update dependency mocha to v11.7.0 ([#338](https://github.com/wmfs/asl-choice-processor/issues/338)) ([b144ea5](https://github.com/wmfs/asl-choice-processor/commit/b144ea51c1bb77b2c90773234e2c5d797978de90))
* **deps-dev:** update dependency mocha to v11.7.1 ([#339](https://github.com/wmfs/asl-choice-processor/issues/339)) ([b6fa890](https://github.com/wmfs/asl-choice-processor/commit/b6fa890101fa1a29d3b1bce5157c463719a3d55b))
* **deps-dev:** update dependency mocha to v11.7.2 ([#344](https://github.com/wmfs/asl-choice-processor/issues/344)) ([bd47f02](https://github.com/wmfs/asl-choice-processor/commit/bd47f0282029dccfceee3ebd6c0a9ecbe2966c09))
* **deps-dev:** update dependency mocha to v11.7.3 ([#349](https://github.com/wmfs/asl-choice-processor/issues/349)) ([79e06b6](https://github.com/wmfs/asl-choice-processor/commit/79e06b67626b7f9888c2ca0573c3302fdb402bd0))
* **deps-dev:** update dependency mocha to v11.7.4 ([#350](https://github.com/wmfs/asl-choice-processor/issues/350)) ([dc9ec37](https://github.com/wmfs/asl-choice-processor/commit/dc9ec376b012bcf32a147ee32275c12ba639247e))
* **deps-dev:** update dependency nyc to v17 ([aa2690a](https://github.com/wmfs/asl-choice-processor/commit/aa2690a60eead67eb4fb3370320ad905235128c5))
* **deps-dev:** update dependency nyc to v17.1.0 ([c68686a](https://github.com/wmfs/asl-choice-processor/commit/c68686a4da42ca4f2f163120fffe6666df724ae1))
* **deps-dev:** update dependency semantic-release to v22.0.11 ([7dbac24](https://github.com/wmfs/asl-choice-processor/commit/7dbac245abe33f7cb3cc7825eb307de2891c6f62))
* **deps-dev:** update dependency semantic-release to v22.0.12 ([99e057d](https://github.com/wmfs/asl-choice-processor/commit/99e057d25666176e85a64d7ee763f7a41201780a))
* **deps-dev:** update dependency semantic-release to v23 ([ee075d6](https://github.com/wmfs/asl-choice-processor/commit/ee075d6d6e93a406c4b7e96a74c6fe01019543d3))
* **deps-dev:** update dependency semantic-release to v23.0.1 ([3d04328](https://github.com/wmfs/asl-choice-processor/commit/3d043289f3047b214dd333d0aa0938c74f57c83b))
* **deps-dev:** update dependency semantic-release to v23.0.2 ([544c8ef](https://github.com/wmfs/asl-choice-processor/commit/544c8ef0a3f8b9a46d76833be50d33110780a1f5))
* **deps-dev:** update dependency semantic-release to v23.0.3 ([e0eb2f3](https://github.com/wmfs/asl-choice-processor/commit/e0eb2f37d828f11ec89c057a7e157708f54a8148))
* **deps-dev:** update dependency semantic-release to v23.0.4 ([2567678](https://github.com/wmfs/asl-choice-processor/commit/25676783a54f7e8297846502b5032a883b71381d))
* **deps-dev:** update dependency semantic-release to v23.0.5 ([d407743](https://github.com/wmfs/asl-choice-processor/commit/d407743712a854f1a6517d3a4f761b151cb9e373))
* **deps-dev:** update dependency semantic-release to v23.0.6 ([d09b899](https://github.com/wmfs/asl-choice-processor/commit/d09b899bac391d561577930622f2a30f1cda37a5))
* **deps-dev:** update dependency semantic-release to v23.0.7 ([4cb12e0](https://github.com/wmfs/asl-choice-processor/commit/4cb12e008a300f104693de2857282d3048e29ebc))
* **deps-dev:** update dependency semantic-release to v23.0.8 ([67077fc](https://github.com/wmfs/asl-choice-processor/commit/67077fcae83beed34526be55ad0b93f3e1f65647))
* **deps-dev:** update dependency semantic-release to v23.1.1 ([ad5e7b8](https://github.com/wmfs/asl-choice-processor/commit/ad5e7b84d7eb6905e6434e8eb153fdd42d490559))
* **deps-dev:** update dependency semantic-release to v24 ([f8da8ea](https://github.com/wmfs/asl-choice-processor/commit/f8da8ea3c75102bd585faa6095c88b83af913670))
* **deps-dev:** update dependency semantic-release to v24.1.0 ([1ff92cb](https://github.com/wmfs/asl-choice-processor/commit/1ff92cbba9cd92ff092e75220e578e1ebfd97767))
* **deps-dev:** update dependency semantic-release to v24.1.1 ([f3d4e03](https://github.com/wmfs/asl-choice-processor/commit/f3d4e030868d812c099be73a216829e24e643a93))
* **deps-dev:** update dependency semantic-release to v24.1.2 ([cb8155f](https://github.com/wmfs/asl-choice-processor/commit/cb8155f5194763a541c42b2ac59dee5d1f79079a))
* **deps-dev:** update dependency semantic-release to v24.1.3 ([45986fe](https://github.com/wmfs/asl-choice-processor/commit/45986fe435007f12f246b3efbbc6bee6147e04a5))
* **deps-dev:** update dependency semantic-release to v24.2.0 ([d322672](https://github.com/wmfs/asl-choice-processor/commit/d322672cb117eac61568aa0d9510fc9fc3738050))
* **deps-dev:** update dependency semantic-release to v24.2.1 ([#324](https://github.com/wmfs/asl-choice-processor/issues/324)) ([f9d363b](https://github.com/wmfs/asl-choice-processor/commit/f9d363ba1b31975f069ec78e1748fc8bb7e1a266))
* **deps-dev:** update dependency semantic-release to v24.2.2 ([#327](https://github.com/wmfs/asl-choice-processor/issues/327)) ([35f21c1](https://github.com/wmfs/asl-choice-processor/commit/35f21c115c4a057f410da2b7689d26e4e5399b17))
* **deps-dev:** update dependency semantic-release to v24.2.3 ([#328](https://github.com/wmfs/asl-choice-processor/issues/328)) ([4c803b7](https://github.com/wmfs/asl-choice-processor/commit/4c803b7155494629956191dacd3d9cb43010457e))
* **deps-dev:** update dependency semantic-release to v24.2.4 ([#331](https://github.com/wmfs/asl-choice-processor/issues/331)) ([5cd4d76](https://github.com/wmfs/asl-choice-processor/commit/5cd4d767457fd76bba8c3fea0b19aa501c862f86))
* **deps-dev:** update dependency semantic-release to v24.2.5 ([#335](https://github.com/wmfs/asl-choice-processor/issues/335)) ([aa92d27](https://github.com/wmfs/asl-choice-processor/commit/aa92d27dbbdf2d2f03ff52522227f5d2f6d1b7a5))
* **deps-dev:** update dependency semantic-release to v24.2.6 ([#340](https://github.com/wmfs/asl-choice-processor/issues/340)) ([7b526e2](https://github.com/wmfs/asl-choice-processor/commit/7b526e2edbaf6f80641a69a253a544362350b411))
* **deps-dev:** update dependency semantic-release to v24.2.7 ([#342](https://github.com/wmfs/asl-choice-processor/issues/342)) ([a0086ce](https://github.com/wmfs/asl-choice-processor/commit/a0086ce336810d48291b978217931c1d51d32b1a))
* **deps-dev:** update dependency semantic-release to v24.2.8 ([#346](https://github.com/wmfs/asl-choice-processor/issues/346)) ([e1a9e53](https://github.com/wmfs/asl-choice-processor/commit/e1a9e53b619b6c3f299edc004166fed594286fd9))
* **deps-dev:** update dependency semantic-release to v24.2.9 ([#347](https://github.com/wmfs/asl-choice-processor/issues/347)) ([63d6dcc](https://github.com/wmfs/asl-choice-processor/commit/63d6dcc32323dcca21f13efa4c5ea3de31f57770))
* **deps-dev:** update dependency semantic-release to v25 ([#351](https://github.com/wmfs/asl-choice-processor/issues/351)) ([22649a6](https://github.com/wmfs/asl-choice-processor/commit/22649a63dbedcc00057e9ff90a4f1c201eacbe24))
* **deps-dev:** update dependency semantic-release to v25.0.1 ([#352](https://github.com/wmfs/asl-choice-processor/issues/352)) ([05cacd2](https://github.com/wmfs/asl-choice-processor/commit/05cacd2f9b386f91397ab4b9cc24dfbdde0f05e7))
* **deps-dev:** update dependency standard to v17.1.1 ([74e0486](https://github.com/wmfs/asl-choice-processor/commit/74e048667dcca2f5c6a6ace0ae2561279765ffd0))
* **deps-dev:** update dependency standard to v17.1.2 ([bd39417](https://github.com/wmfs/asl-choice-processor/commit/bd39417d4355ccf791cd2f7855cc773b8a90d92c))
* **deps:** revert chai to non-esm ([dab58d4](https://github.com/wmfs/asl-choice-processor/commit/dab58d443a036b8acc22b992d228db255b674107))

## [1.24.1](https://github.com/wmfs/asl-choice-processor/compare/v1.24.0...v1.24.1) (2023-12-11)


### Bug Fixes

* **includes:** check for array ([40c7698](https://github.com/wmfs/asl-choice-processor/commit/40c7698d716099d8f96aad7e1ec1be0a9a7f0a5e))

# [1.24.0](https://github.com/wmfs/asl-choice-processor/compare/v1.23.0...v1.24.0) (2022-09-15)


### ✨ Features

* IsBoolean operator ([b2ef9da](https://github.com/wmfs/asl-choice-processor/commit/b2ef9da9440fd8fd97f6ca413e6ac1947b31f546))
* IsString operator ([52fcedd](https://github.com/wmfs/asl-choice-processor/commit/52fcedd2df00c03027369882986f7d63c541a87c))


### 📦 Code Refactoring

* tidy up IsNull and extend tests ([f5efe84](https://github.com/wmfs/asl-choice-processor/commit/f5efe84d1590c6d47dede3faeaa366c5012fbd0f))
* tidy up IsUndefined and extend tests ([00dea40](https://github.com/wmfs/asl-choice-processor/commit/00dea40f86d7bf5932841807d05ec6c73264941e))

# [1.23.0](https://github.com/wmfs/asl-choice-processor/compare/v1.22.0...v1.23.0) (2022-08-12)


### ✨ Features

* added IsPresent support ([a4329d9](https://github.com/wmfs/asl-choice-processor/commit/a4329d9d073a978164ecf9af60c0e61c404e6360))


### 🛠 Builds

* **deps-dev:** bump codecov from 3.8.2 to 3.8.3 ([712bddd](https://github.com/wmfs/asl-choice-processor/commit/712bddd2ba73ce27d34a1c51efff23c1ee74fe9a))
* **deps-dev:** bump mocha from 8.4.0 to 9.0.0 ([64aa3d0](https://github.com/wmfs/asl-choice-processor/commit/64aa3d08cfb596ef4a41e4387a9fb1124231945a))
* **deps-dev:** bump mocha from 9.0.0 to 9.0.1 ([050993c](https://github.com/wmfs/asl-choice-processor/commit/050993c781b17c04ff1d69f3a12e442ac3cbfed2))
* **deps-dev:** bump mocha from 9.0.1 to 9.0.2 ([a40efde](https://github.com/wmfs/asl-choice-processor/commit/a40efde5d8b8337819ff24e04eb9ddeba3454a73))
* **deps-dev:** bump mocha from 9.0.2 to 9.0.3 ([e6a16c0](https://github.com/wmfs/asl-choice-processor/commit/e6a16c0d192f0ea5fab80d4f74af606b09fbb8a1))
* **deps-dev:** bump semantic-release from 17.4.2 to 17.4.3 ([5c714e4](https://github.com/wmfs/asl-choice-processor/commit/5c714e436c8a6a2654cdc0a4ea3cc4b4c4f200ed))
* **deps-dev:** bump semantic-release from 17.4.3 to 17.4.4 ([afc6af8](https://github.com/wmfs/asl-choice-processor/commit/afc6af89d2d1a1c0b20afee7f36a0fa38ab32a68))
* **deps-dev:** update dependency [@semantic-release](https://github.com/semantic-release)/changelog to v6 ([a2f795f](https://github.com/wmfs/asl-choice-processor/commit/a2f795f42a99e1cc120acce816733b7da5100cf2))
* **deps-dev:** update dependency [@semantic-release](https://github.com/semantic-release)/git to v10 ([d986753](https://github.com/wmfs/asl-choice-processor/commit/d986753b02758935c5dc42c39b581e9e0057a687))
* **deps-dev:** update dependency [@semantic-release](https://github.com/semantic-release)/git to v9.0.1 ([16b753d](https://github.com/wmfs/asl-choice-processor/commit/16b753d1ab1cebed3ba839213f1336ed23397127))
* **deps-dev:** update dependency chai to v4.3.5 ([2f3103c](https://github.com/wmfs/asl-choice-processor/commit/2f3103cc87e410ce47bd7fa27817ff3cb0fa7a7a))
* **deps-dev:** update dependency chai to v4.3.6 ([2ad7add](https://github.com/wmfs/asl-choice-processor/commit/2ad7add962a0b60b483f3b81357bd5b367702e9f))
* **deps-dev:** update dependency mocha to v10 ([2233142](https://github.com/wmfs/asl-choice-processor/commit/2233142a3925884e4826a79cdebf6e59b3486177))
* **deps-dev:** update dependency mocha to v9.1.0 ([fc4b92f](https://github.com/wmfs/asl-choice-processor/commit/fc4b92f4ba0d78f36db2bd1f880ca77b2c29ed5b))
* **deps-dev:** update dependency mocha to v9.1.1 ([0ad11d8](https://github.com/wmfs/asl-choice-processor/commit/0ad11d8c5ce49fbf681fd2a9b2a97a074ed91bdf))
* **deps-dev:** update dependency mocha to v9.1.2 ([932f4f4](https://github.com/wmfs/asl-choice-processor/commit/932f4f4583a107e700474acb533b8ec8df7afe8e))
* **deps-dev:** update dependency mocha to v9.1.3 ([47ce905](https://github.com/wmfs/asl-choice-processor/commit/47ce90568f29cfb435144cec6fa0ad6dbe42b001))
* **deps-dev:** update dependency mocha to v9.1.4 ([0402f9a](https://github.com/wmfs/asl-choice-processor/commit/0402f9aa14fcbdf4f2ff5e7c7bb22ca224609bf0))
* **deps-dev:** update dependency mocha to v9.2.0 ([1566cb7](https://github.com/wmfs/asl-choice-processor/commit/1566cb75fffa6f2a37a6ca2c08ab79b5795d0365))
* **deps-dev:** update dependency mocha to v9.2.1 ([764cec8](https://github.com/wmfs/asl-choice-processor/commit/764cec85cb4dbcadd3c0b1c65624e0b4c0ec6ac1))
* **deps-dev:** update dependency mocha to v9.2.2 ([49f264e](https://github.com/wmfs/asl-choice-processor/commit/49f264e9a9e4d588ff649d42793027c7785f13b2))
* **deps-dev:** update dependency semantic-release to v17.4.5 ([d5847a0](https://github.com/wmfs/asl-choice-processor/commit/d5847a0ae6fe34f87157271645d09219980bf33d))
* **deps-dev:** update dependency semantic-release to v17.4.6 ([9e1eae6](https://github.com/wmfs/asl-choice-processor/commit/9e1eae62e7b59526d68054069a757c4a486dcc49))
* **deps-dev:** update dependency semantic-release to v17.4.7 ([3cc6787](https://github.com/wmfs/asl-choice-processor/commit/3cc6787c40a2410c6e7d979ae1b99528fe99f63d))
* **deps-dev:** update dependency semantic-release to v18 ([a2637ad](https://github.com/wmfs/asl-choice-processor/commit/a2637ad438cf3562130918cedefc67bb20994c26))
* **deps-dev:** update dependency semantic-release to v18.0.1 ([4fba981](https://github.com/wmfs/asl-choice-processor/commit/4fba9817255c605ffcdee3f39704bb5932aa2693))
* **deps-dev:** update dependency semantic-release to v19 ([5c5442f](https://github.com/wmfs/asl-choice-processor/commit/5c5442f7421dcaeab81c2de3d8aee113b02639ef))
* **deps-dev:** update dependency semantic-release to v19.0.3 ([a6747df](https://github.com/wmfs/asl-choice-processor/commit/a6747dfdc80b51e34b9b52427c52a4e09bf87f8f))
* **deps-dev:** update dependency standard to v16.0.4 ([d760224](https://github.com/wmfs/asl-choice-processor/commit/d760224bb33f2a964ed173a33c51fa290f60a9b8))
* **deps-dev:** update dependency standard to v17 ([56d5e3f](https://github.com/wmfs/asl-choice-processor/commit/56d5e3f059839530235ba16b657b7272e91b988b))
* **deps-dev:** update semantic-release monorepo ([bc62bcd](https://github.com/wmfs/asl-choice-processor/commit/bc62bcd1f225747199d6510f39a8cf46bfb238e6))


### ♻️ Chores

* add renovate config [ch6600] ([9de7776](https://github.com/wmfs/asl-choice-processor/commit/9de77760c6fa816550069d4f496d3cf68e23b086))


### 💎 Styles

* standard ([86c9d94](https://github.com/wmfs/asl-choice-processor/commit/86c9d9421b88b6463e91682d52497eb1e82a5e8a))

# [1.22.0](https://github.com/wmfs/asl-choice-processor/compare/v1.21.0...v1.22.0) (2021-05-11)


### 🛠 Builds

* **deps:** revert jsonpath to 1.1.1 [ch6167] ([0c95473](https://github.com/wmfs/asl-choice-processor/commit/0c95473a44b601b8ba080d78c6c237ab5604955e))

# [1.21.0](https://github.com/wmfs/asl-choice-processor/compare/v1.20.0...v1.21.0) (2021-05-10)


### 🛠 Builds

* **deps:** use master branch for wmfs/jsonpath [ch6167] ([e3c98cf](https://github.com/wmfs/asl-choice-processor/commit/e3c98cf13aa2f47c146eea43a536bcdcc9aaf913))

# [1.20.0](https://github.com/wmfs/asl-choice-processor/compare/v1.19.0...v1.20.0) (2021-05-10)


### 🛠 Builds

* **deps:** bump jsonpath from 1.1.0 to 1.1.1 ([3a838e6](https://github.com/wmfs/asl-choice-processor/commit/3a838e6d423c13e8436780125a165dbd963c81a8))
* **deps-dev:** bump chai from 4.3.0 to 4.3.1 ([0e8bd6a](https://github.com/wmfs/asl-choice-processor/commit/0e8bd6aa6415df51c945c75f82c843cebaf97592))
* **deps-dev:** bump chai from 4.3.1 to 4.3.2 ([c27e099](https://github.com/wmfs/asl-choice-processor/commit/c27e099160e40479b844cf6d58c66405f1d27620))
* **deps-dev:** bump chai from 4.3.2 to 4.3.3 ([d1aa035](https://github.com/wmfs/asl-choice-processor/commit/d1aa035edc329647d0e4dc94bbbbf8b63abcddc1))
* **deps-dev:** bump chai from 4.3.3 to 4.3.4 ([10565a8](https://github.com/wmfs/asl-choice-processor/commit/10565a8ecb9a10dad5007ebbcc8c5a27f8fc048f))
* **deps-dev:** bump codecov from 3.8.1 to 3.8.2 ([faa18b8](https://github.com/wmfs/asl-choice-processor/commit/faa18b8eddadd52773bfd006b2478341dbabff46))
* **deps-dev:** bump mocha from 8.3.0 to 8.3.1 ([292e3b0](https://github.com/wmfs/asl-choice-processor/commit/292e3b093c6b051e49a51ce382763ac759f3fbc4))
* **deps-dev:** bump mocha from 8.3.1 to 8.3.2 ([3f413a9](https://github.com/wmfs/asl-choice-processor/commit/3f413a982a843eba69508b8a156df255758c8a67))
* **deps-dev:** bump mocha from 8.3.2 to 8.4.0 ([e0bc522](https://github.com/wmfs/asl-choice-processor/commit/e0bc52251c9d5093082bdfa4a996958cb3e6af43))
* **deps-dev:** bump semantic-release from 17.3.9 to 17.4.0 ([cd6596b](https://github.com/wmfs/asl-choice-processor/commit/cd6596b57f8e3c883b725dcf2ce699b256f773c4))
* **deps-dev:** bump semantic-release from 17.4.0 to 17.4.1 ([88a69f6](https://github.com/wmfs/asl-choice-processor/commit/88a69f6d8bf3db4f95374ea5a36976fb39877568))
* **deps-dev:** bump semantic-release from 17.4.1 to 17.4.2 ([2828779](https://github.com/wmfs/asl-choice-processor/commit/28287794378a1ea45f7d9acab9327e6e27043843))

# [1.19.0](https://github.com/wmfs/asl-choice-processor/compare/v1.18.0...v1.19.0) (2021-02-24)


### 🛠 Builds

* **deps:** bump lodash from 4.17.20 to 4.17.21 ([94cdc94](https://github.com/wmfs/asl-choice-processor/commit/94cdc9457e01ba515f44013f6abf687b98e56071))
* **deps-dev:** bump chai from 4.2.0 to 4.3.0 ([eca7e0d](https://github.com/wmfs/asl-choice-processor/commit/eca7e0dd1d0e02680fc2458fdcb6fca3f6715949))
* **deps-dev:** bump mocha from 8.2.1 to 8.3.0 ([045e5f4](https://github.com/wmfs/asl-choice-processor/commit/045e5f46ddba05282a62398f80afc510d1ef5aa7))
* **deps-dev:** bump semantic-release from 17.3.3 to 17.3.4 ([cefa702](https://github.com/wmfs/asl-choice-processor/commit/cefa7020dcdd3c46c1cf327f64061a2b40df2578))
* **deps-dev:** bump semantic-release from 17.3.4 to 17.3.5 ([f65d5f3](https://github.com/wmfs/asl-choice-processor/commit/f65d5f37710dcb2c1874a18ca50fb7b7de2c7d3f))
* **deps-dev:** bump semantic-release from 17.3.5 to 17.3.6 ([13decf4](https://github.com/wmfs/asl-choice-processor/commit/13decf4ef55b2554ca0394242c52ce98286df640))
* **deps-dev:** bump semantic-release from 17.3.6 to 17.3.7 ([574d1c0](https://github.com/wmfs/asl-choice-processor/commit/574d1c0898e7b11b2e825d72cebfd252e7ed2036))
* **deps-dev:** bump semantic-release from 17.3.7 to 17.3.8 ([ab2cb63](https://github.com/wmfs/asl-choice-processor/commit/ab2cb63f1097577ed7838f5df6842feeeb61b685))
* **deps-dev:** bump semantic-release from 17.3.8 to 17.3.9 ([9b799d4](https://github.com/wmfs/asl-choice-processor/commit/9b799d4cfbf596f792ee1ef9a0b3fbe5f4c82740))

# [1.18.0](https://github.com/wmfs/asl-choice-processor/compare/v1.17.0...v1.18.0) (2021-01-19)


### 🛠 Builds

* **deps:** bump jsonpath from 1.0.2 to 1.1.0 ([12ef282](https://github.com/wmfs/asl-choice-processor/commit/12ef2822863d2b37bf7fd011449dec2817b7cb56))
* **deps-dev:** bump codecov from 3.8.0 to 3.8.1 ([092b25c](https://github.com/wmfs/asl-choice-processor/commit/092b25c253448eb3eb36d6f07bd8e25971068c3d))
* **deps-dev:** bump mocha from 8.2.0 to 8.2.1 ([cfd3f33](https://github.com/wmfs/asl-choice-processor/commit/cfd3f330e1a99489345a319c8c4b195b7dd0e548))
* **deps-dev:** bump semantic-release from 17.2.1 to 17.2.2 ([8bc6bc1](https://github.com/wmfs/asl-choice-processor/commit/8bc6bc1406b25af6be0d711d33a20d4e8de01ce8))
* **deps-dev:** bump semantic-release from 17.2.2 to 17.2.3 ([94812e5](https://github.com/wmfs/asl-choice-processor/commit/94812e521b4293e0a88b010bacbc10f528a4e362))
* **deps-dev:** bump semantic-release from 17.2.3 to 17.2.4 ([8fb8869](https://github.com/wmfs/asl-choice-processor/commit/8fb886950923ae7bdb1a8892a00b3a12c8aa1122))
* **deps-dev:** bump semantic-release from 17.2.4 to 17.3.0 ([3362640](https://github.com/wmfs/asl-choice-processor/commit/33626402e94d2ab25a324d90c9babee1f51e295e))
* **deps-dev:** bump semantic-release from 17.3.0 to 17.3.1 ([b2e5f63](https://github.com/wmfs/asl-choice-processor/commit/b2e5f634ee7a2154ab7aa29261b6960dd36630df))
* **deps-dev:** bump semantic-release from 17.3.1 to 17.3.2 ([9b75aaf](https://github.com/wmfs/asl-choice-processor/commit/9b75aaf8c364877b6ba778e1f7996f9d20275816))
* **deps-dev:** bump semantic-release from 17.3.2 to 17.3.3 ([d2ebd9f](https://github.com/wmfs/asl-choice-processor/commit/d2ebd9f738c4a112e982812842bdf11352524c9d))
* **deps-dev:** bump standard from 15.0.1 to 16.0.0 ([265efa8](https://github.com/wmfs/asl-choice-processor/commit/265efa8b4188adad7c59bec1127911ff200d990e))
* **deps-dev:** bump standard from 16.0.0 to 16.0.1 ([64e90f4](https://github.com/wmfs/asl-choice-processor/commit/64e90f46855bfb9ab6848f360db208b7133430cb))
* **deps-dev:** bump standard from 16.0.1 to 16.0.2 ([d1bde02](https://github.com/wmfs/asl-choice-processor/commit/d1bde022872c0b08b77af6472ea361047690428c))
* **deps-dev:** bump standard from 16.0.2 to 16.0.3 ([532d879](https://github.com/wmfs/asl-choice-processor/commit/532d8791dbf31c51492d78ab9ec28f22939fc9f2))

# [1.17.0](https://github.com/wmfs/asl-choice-processor/compare/v1.16.0...v1.17.0) (2020-10-29)


### ✨ Features

* IsNull, Path operators, more testing ([c8feba9](https://github.com/wmfs/asl-choice-processor/commit/c8feba9724b1c2740d8c97bc2c1cd937b77618fd))
* refactor and enable And, Not, Or operators with tests ([936bb39](https://github.com/wmfs/asl-choice-processor/commit/936bb39cefb98717dba89acf1370b940da39152b))


### 🛠 Builds

* **deps-dev:** bump codecov from 3.7.2 to 3.8.0 ([7b51e45](https://github.com/wmfs/asl-choice-processor/commit/7b51e459c3f2b611f4cf3fc599c09c4bd80a57ab))
* **deps-dev:** bump cz-conventional-changelog from 3.2.0 to 3.2.1 ([49c1317](https://github.com/wmfs/asl-choice-processor/commit/49c13175a38c6fc4ef2759fe6d5e136cebff02d6))
* **deps-dev:** bump cz-conventional-changelog from 3.2.1 to 3.3.0 ([ca23925](https://github.com/wmfs/asl-choice-processor/commit/ca23925c3fdc4a9e9fba72a9778e95875f7d98f6))
* **deps-dev:** bump mocha from 8.1.1 to 8.1.2 ([6dcf6c5](https://github.com/wmfs/asl-choice-processor/commit/6dcf6c5d4e85e8e084974809f0621cc10f107c77))
* **deps-dev:** bump mocha from 8.1.2 to 8.1.3 ([c98dd2f](https://github.com/wmfs/asl-choice-processor/commit/c98dd2ff014ee69a8844cb9f8d3a8c6163e2c8d1))
* **deps-dev:** bump mocha from 8.1.3 to 8.2.0 ([4d48e1b](https://github.com/wmfs/asl-choice-processor/commit/4d48e1b1aa233d37f57533729d45f12896293ef4))
* **deps-dev:** bump semantic-release from 17.1.1 to 17.1.2 ([02286bf](https://github.com/wmfs/asl-choice-processor/commit/02286bf82e9ff039c2bb9ff18f430f0fb9652cc9))
* **deps-dev:** bump semantic-release from 17.1.2 to 17.2.0 ([135bea2](https://github.com/wmfs/asl-choice-processor/commit/135bea2e315b420558d5e1b61be23172b7553bff))
* **deps-dev:** bump semantic-release from 17.2.0 to 17.2.1 ([4c812fd](https://github.com/wmfs/asl-choice-processor/commit/4c812fd54d9468e7093273641b010d3fad6dc5d9))
* **deps-dev:** bump standard from 14.3.4 to 15.0.0 ([7945065](https://github.com/wmfs/asl-choice-processor/commit/7945065cf301835d8062f2301b0be19f99c12f38))
* **deps-dev:** bump standard from 15.0.0 to 15.0.1 ([7188093](https://github.com/wmfs/asl-choice-processor/commit/71880931d6147aadeaa9d749c6ac069e96ce80dc))


### 📦 Code Refactoring

* rename property for the operator function ([c91d570](https://github.com/wmfs/asl-choice-processor/commit/c91d570f099e43108232209caab7edce0163a096))


### ⚙️ Continuous Integrations

* **circle:** authenticate Docker image pull [ch2767] ([9e2160d](https://github.com/wmfs/asl-choice-processor/commit/9e2160dd86df94b41f47e75fb6134860a4801f3b))
* **circle:** cache dependencies [ch2770] ([c46e3ce](https://github.com/wmfs/asl-choice-processor/commit/c46e3cea7c0480bb40cdd40085d9bfab7ca72843))
* **circle:** separate linting job [ch1009] ([ffcdcb6](https://github.com/wmfs/asl-choice-processor/commit/ffcdcb68b35ff9a211f6d139d8b0acb86e56233c))
* **circle:** update build environment variable context name [ch2771] ([2b65e75](https://github.com/wmfs/asl-choice-processor/commit/2b65e75ac47caddd56a3327f299acefd4837d85a))


### 💎 Styles

* standard fix ([dca19fa](https://github.com/wmfs/asl-choice-processor/commit/dca19fa215dbba85359dfc3529cbdaa174576be4))

# [1.16.0](https://github.com/wmfs/asl-choice-processor/compare/v1.15.0...v1.16.0) (2020-08-17)


### 🛠 Builds

* **deps:** bump lodash from 4.17.19 to 4.17.20 ([be3d251](https://github.com/wmfs/asl-choice-processor/commit/be3d2513d8991acd8d1509563203af35522ba40e))
* **deps-dev:** bump codecov from 3.7.0 to 3.7.1 ([d552d76](https://github.com/wmfs/asl-choice-processor/commit/d552d768d191be28326515950065bc38f07486d1))
* **deps-dev:** bump codecov from 3.7.1 to 3.7.2 ([c36354c](https://github.com/wmfs/asl-choice-processor/commit/c36354cdc310d39026cb3bdf088e8ee848e444f5))
* **deps-dev:** bump mocha from 8.0.1 to 8.1.0 ([1e0d1bb](https://github.com/wmfs/asl-choice-processor/commit/1e0d1bbdf99262e213a1375b9a13b957cfd14584))
* **deps-dev:** bump mocha from 8.1.0 to 8.1.1 ([978ab63](https://github.com/wmfs/asl-choice-processor/commit/978ab63434409398ea90d38d58e27bb9b96c1a6c))


### ⚙️ Continuous Integrations

* **circle:** separate lint job [ch1009] ([36c9754](https://github.com/wmfs/asl-choice-processor/commit/36c9754c45aa0fe68e4e124e93945cb49b5c7ab2))

# [1.15.0](https://github.com/wmfs/asl-choice-processor/compare/v1.14.0...v1.15.0) (2020-07-13)


### 🛠 Builds

* **deps:** bump lodash from 4.17.15 to 4.17.19 ([c87aeab](https://github.com/wmfs/asl-choice-processor/commit/c87aeab8ad6dcf9ab06bf499a276711c548f054c))
* **deps-dev:** bump [@semantic-release](https://github.com/semantic-release)/changelog from 3.0.6 to 5.0.0 ([fb4b786](https://github.com/wmfs/asl-choice-processor/commit/fb4b7865efa27fdbcdd84acddca519a59b9884b2))
* **deps-dev:** bump [@semantic-release](https://github.com/semantic-release)/changelog from 5.0.0 to 5.0.1 ([20b0db0](https://github.com/wmfs/asl-choice-processor/commit/20b0db0004c801c331be52b39e37745277b61d84))
* **deps-dev:** bump [@semantic-release](https://github.com/semantic-release)/git from 7.0.18 to 9.0.0 ([9e4b2d6](https://github.com/wmfs/asl-choice-processor/commit/9e4b2d6014570d94cf950407ba9b1f6e88e61287))
* **deps-dev:** bump codecov from 3.6.1 to 3.6.2 ([0b14e53](https://github.com/wmfs/asl-choice-processor/commit/0b14e537451fbc04b6a314367fbe04f7f6e38a83))
* **deps-dev:** bump codecov from 3.6.2 to 3.6.3 ([1f76704](https://github.com/wmfs/asl-choice-processor/commit/1f76704b61597523aac87383fe65452f7a40a1e7))
* **deps-dev:** bump codecov from 3.6.3 to 3.6.4 ([377c2d3](https://github.com/wmfs/asl-choice-processor/commit/377c2d3496243ebebf01e433a19cd00502e1711f))
* **deps-dev:** bump codecov from 3.6.4 to 3.6.5 ([c05ec4c](https://github.com/wmfs/asl-choice-processor/commit/c05ec4c7ecfd3a97d96b04c604d70dbbcbfda32f))
* **deps-dev:** bump codecov from 3.6.5 to 3.7.0 ([1f1033f](https://github.com/wmfs/asl-choice-processor/commit/1f1033f13c0f2f5467c8d7d6c5fb5c9127dae98a))
* **deps-dev:** bump conventional-changelog-metahub from 3.0.0 to 4.0.0 ([609e76f](https://github.com/wmfs/asl-choice-processor/commit/609e76fe6dc92f1e4bafb2c40e2f9e1ea3bd148e))
* **deps-dev:** bump conventional-changelog-metahub from 4.0.0 to 4.0.1 ([443fcb8](https://github.com/wmfs/asl-choice-processor/commit/443fcb84b95cefe4d3e93665a29acdefa50161de))
* **deps-dev:** bump cz-conventional-changelog from 3.0.2 to 3.1.0 ([59467b0](https://github.com/wmfs/asl-choice-processor/commit/59467b03e4102fb03926379b89a44a5c692da673))
* **deps-dev:** bump cz-conventional-changelog from 3.1.0 to 3.2.0 ([aa5ab47](https://github.com/wmfs/asl-choice-processor/commit/aa5ab47ed62a6b99886d9b0cbb375bdb9957082d))
* **deps-dev:** bump mocha from 6.2.2 to 7.0.0 ([513844d](https://github.com/wmfs/asl-choice-processor/commit/513844d8c0ab14ec2c06be73c91589d0c89151df))
* **deps-dev:** bump mocha from 7.0.0 to 7.0.1 ([628ca15](https://github.com/wmfs/asl-choice-processor/commit/628ca15de71071f23a9b98522b98d7ed4e6a564b))
* **deps-dev:** bump mocha from 7.0.1 to 7.1.0 ([918549a](https://github.com/wmfs/asl-choice-processor/commit/918549afd8fa135ae9779fcde37d1cdab32e0226))
* **deps-dev:** bump mocha from 7.1.0 to 7.1.1 ([2bcfa29](https://github.com/wmfs/asl-choice-processor/commit/2bcfa29f8c40164432a1cc7751d295ecb36538f4))
* **deps-dev:** bump mocha from 7.1.1 to 7.1.2 ([9f6d55c](https://github.com/wmfs/asl-choice-processor/commit/9f6d55c86e4e926f7b4a1a82a9d3ba33e899ad41))
* **deps-dev:** bump mocha from 7.1.2 to 7.2.0 ([b038f9a](https://github.com/wmfs/asl-choice-processor/commit/b038f9a818ef471655d0f253358f3a2fa7504019))
* **deps-dev:** bump mocha from 7.2.0 to 8.0.1 ([06aff93](https://github.com/wmfs/asl-choice-processor/commit/06aff9345a7cb9fd71ef235d4db4bd81a062e485))
* **deps-dev:** bump nyc from 15.0.0 to 15.0.1 ([0303aa6](https://github.com/wmfs/asl-choice-processor/commit/0303aa6d6da6542f9c0aa7c35a10b47fcabad6af))
* **deps-dev:** bump nyc from 15.0.1 to 15.1.0 ([29406eb](https://github.com/wmfs/asl-choice-processor/commit/29406eb6b9f3a8735a25ae8ee067107502d75027))
* **deps-dev:** bump packages ([038e8ab](https://github.com/wmfs/asl-choice-processor/commit/038e8ab26d1654c58b7f22c26e4f02cd3b7ba76f))
* **deps-dev:** bump semantic-release from 15.14.0 to 17.0.2 ([989547d](https://github.com/wmfs/asl-choice-processor/commit/989547dd8bbb2b74c68b5b70eec058512dd35de9))
* **deps-dev:** bump semantic-release from 17.0.2 to 17.0.3 ([36ec46f](https://github.com/wmfs/asl-choice-processor/commit/36ec46fc16c80a73ed428ceafd9b9ca7be6d6df6))
* **deps-dev:** bump semantic-release from 17.0.3 to 17.0.4 ([aacc1ac](https://github.com/wmfs/asl-choice-processor/commit/aacc1ac145f6c7c3525b9f98c42e499b14a1d48d))
* **deps-dev:** bump semantic-release from 17.0.4 to 17.0.5 ([e819097](https://github.com/wmfs/asl-choice-processor/commit/e819097b97c9229f25a866ee3040bcc49be9353a))
* **deps-dev:** bump semantic-release from 17.0.5 to 17.0.6 ([59a0bf1](https://github.com/wmfs/asl-choice-processor/commit/59a0bf16fa0a6fe9af4be62d4d447b0a2b9fae14))
* **deps-dev:** bump semantic-release from 17.0.6 to 17.0.7 ([513f4d4](https://github.com/wmfs/asl-choice-processor/commit/513f4d463ecebd1616e522f907c6ce13c5a1805a))
* **deps-dev:** bump semantic-release from 17.0.7 to 17.0.8 ([09fcc57](https://github.com/wmfs/asl-choice-processor/commit/09fcc573812ed80a9be5a1f1025f6ffcc3d74825))
* **deps-dev:** bump semantic-release from 17.0.8 to 17.1.0 ([a5a116d](https://github.com/wmfs/asl-choice-processor/commit/a5a116dc9761cf85154e8c0329736f7ff078cb68))
* **deps-dev:** bump semantic-release from 17.1.0 to 17.1.1 ([c300037](https://github.com/wmfs/asl-choice-processor/commit/c30003780aed22c3c681cdac66ce991290ee1876))
* **deps-dev:** bump standard from 14.3.1 to 14.3.2 ([bfe6206](https://github.com/wmfs/asl-choice-processor/commit/bfe6206feff708a6c03e83564c4eb3ccb1451a1e))
* **deps-dev:** bump standard from 14.3.2 to 14.3.3 ([26d5104](https://github.com/wmfs/asl-choice-processor/commit/26d5104d43786e8b30353054cd5f580f0c99bd89))
* **deps-dev:** bump standard from 14.3.3 to 14.3.4 ([cdb792c](https://github.com/wmfs/asl-choice-processor/commit/cdb792cfe4c42ccd38aecca60b4ceb18ef73b18e))
* Removed unused boom and debug dependencies. ([054aefb](https://github.com/wmfs/asl-choice-processor/commit/054aefb99f08d70e7c8e2b7013f78e801af3a699))
* **deps-dev:** update [@semantic-release](https://github.com/semantic-release)/changelog requirement ([05580ba](https://github.com/wmfs/asl-choice-processor/commit/05580ba64dce8998c0a68d6c57d25368d523ff1a))
* **deps-dev:** update [@semantic-release](https://github.com/semantic-release)/git requirement ([d1924d6](https://github.com/wmfs/asl-choice-processor/commit/d1924d66b4dea37fcaa242f4c21b7a8b319b400b))
* **deps-dev:** update codecov requirement from 3.1.0 to 3.5.0 ([c247916](https://github.com/wmfs/asl-choice-processor/commit/c247916ae8b5acd92cdb8d4e8be8ef22ea7df87c))
* **deps-dev:** update cz-conventional-changelog requirement ([85ede2e](https://github.com/wmfs/asl-choice-processor/commit/85ede2efb2b56e9d533020a14daa4887db850e8c))
* **deps-dev:** update mocha requirement from 6.1.4 to 6.2.0 ([8f8aa1d](https://github.com/wmfs/asl-choice-processor/commit/8f8aa1d8047193ba80265681d7b3d9e215c1d489))
* **deps-dev:** update semantic-release requirement ([547ce22](https://github.com/wmfs/asl-choice-processor/commit/547ce2279b5417aff547c3c9f212fa87fdc7171a))
* **deps-dev:** update standard requirement from 12.0.1 to 14.3.1 ([747cf3f](https://github.com/wmfs/asl-choice-processor/commit/747cf3f09abdf5c9b19b04991f9789507a50d476))


### ⚙️ Continuous Integrations

* **circle:** add context env var config to config.yml ([8edb244](https://github.com/wmfs/asl-choice-processor/commit/8edb2448f220085437c649b018e5ddd4375dbf52))
* **circle:** use updated circle node image [skip ci] ([8e7ceb0](https://github.com/wmfs/asl-choice-processor/commit/8e7ceb0f7af9302d5b2ff6f784197b2547f2e071))


### 💎 Styles

* Do not access Object.prototype method 'hasOwnProperty' from target object ([65cd889](https://github.com/wmfs/asl-choice-processor/commit/65cd88911f9eb6b987566aefd4f7f127b8b8d40b))
* standard --fix ([b25f11f](https://github.com/wmfs/asl-choice-processor/commit/b25f11f2f1100582455383a6fd73d9edb2ae3842))

# [1.14.0](https://github.com/wmfs/asl-choice-processor/compare/v1.13.0...v1.14.0) (2019-09-09)


### 🛠 Builds

* **deps:** update jsonpath requirement from 1.0.0 to 1.0.2 ([5516665](https://github.com/wmfs/asl-choice-processor/commit/5516665))

# [1.13.0](https://github.com/wmfs/asl-choice-processor/compare/v1.12.0...v1.13.0) (2019-09-09)


### 🛠 Builds

* **deps:** update lodash requirement from 4.17.14 to 4.17.15 ([7a6f614](https://github.com/wmfs/asl-choice-processor/commit/7a6f614))

# [1.12.0](https://github.com/wmfs/asl-choice-processor/compare/v1.11.0...v1.12.0) (2019-07-11)


### 🛠 Builds

* **deps:** update lodash requirement from 4.17.11 to 4.17.14 ([49f7d78](https://github.com/wmfs/asl-choice-processor/commit/49f7d78))
* **deps-dev:** update mocha requirement from 5.2.0 to 6.1.4 ([fc273fd](https://github.com/wmfs/asl-choice-processor/commit/fc273fd))
* **deps-dev:** update nyc requirement from 13.2.0 to 14.1.1 ([b02bdd4](https://github.com/wmfs/asl-choice-processor/commit/b02bdd4))
* **deps-dev:** update semantic-release requirement ([dae2ef2](https://github.com/wmfs/asl-choice-processor/commit/dae2ef2))


### 📚 Documentation

* Add CircleCI badge ([a17b3ec](https://github.com/wmfs/asl-choice-processor/commit/a17b3ec))


### ⚙️ Continuous Integrations

* **circle:** Add CircleCI config ([475cae6](https://github.com/wmfs/asl-choice-processor/commit/475cae6))
* **travis:** Remove Travis config ([8a0cb8b](https://github.com/wmfs/asl-choice-processor/commit/8a0cb8b))

# [1.11.0](https://github.com/wmfs/asl-choice-processor/compare/v1.10.1...v1.11.0) (2019-02-08)


### 🛠 Builds

* **deps:** Bump debug and boom ([f9af421](https://github.com/wmfs/asl-choice-processor/commit/f9af421))
* **deps-dev:** update [@semantic-release](https://github.com/semantic-release)/git requirement ([50c92a3](https://github.com/wmfs/asl-choice-processor/commit/50c92a3))
* **deps-dev:** update semantic-release requirement ([b650789](https://github.com/wmfs/asl-choice-processor/commit/b650789))
* **dev-deps:** Update semantic-release and friends ([801270d](https://github.com/wmfs/asl-choice-processor/commit/801270d))

## [1.10.1](https://github.com/wmfs/asl-choice-processor/compare/v1.10.0...v1.10.1) (2018-12-11)


### 🐛 Bug Fixes

* Choice processor would fail on undefined or null input ([3d6e801](https://github.com/wmfs/asl-choice-processor/commit/3d6e801))


### 🛠 Builds

* **deps-dev:** update semantic-release requirement ([5be0b13](https://github.com/wmfs/asl-choice-processor/commit/5be0b13))
* **deps-dev:** update semantic-release requirement ([037ce9b](https://github.com/wmfs/asl-choice-processor/commit/037ce9b))
* **deps-dev:** update semantic-release requirement ([4e3d064](https://github.com/wmfs/asl-choice-processor/commit/4e3d064))
* **deps-dev:** update semantic-release requirement ([0e437c7](https://github.com/wmfs/asl-choice-processor/commit/0e437c7))
* **deps-dev:** update semantic-release requirement ([169b1e8](https://github.com/wmfs/asl-choice-processor/commit/169b1e8))

# [1.10.0](https://github.com/wmfs/asl-choice-processor/compare/v1.9.0...v1.10.0) (2018-11-03)


### 🛠 Builds

* **deps:** update boom requirement from 7.2.1 to 7.2.2 ([8288a3a](https://github.com/wmfs/asl-choice-processor/commit/8288a3a))
* **deps-dev:** update semantic-release requirement ([8e40599](https://github.com/wmfs/asl-choice-processor/commit/8e40599))

# [1.9.0](https://github.com/wmfs/asl-choice-processor/compare/v1.8.0...v1.9.0) (2018-11-01)


### 🛠 Builds

* **deps:** update boom requirement from 7.2.0 to 7.2.1 ([b2b4644](https://github.com/wmfs/asl-choice-processor/commit/b2b4644))
* **deps-dev:** update [@semantic-release](https://github.com/semantic-release)/changelog requirement ([3b57947](https://github.com/wmfs/asl-choice-processor/commit/3b57947))
* **deps-dev:** update [@semantic-release](https://github.com/semantic-release)/git requirement ([3036878](https://github.com/wmfs/asl-choice-processor/commit/3036878))
* **deps-dev:** update nyc requirement from 13.0.1 to 13.1.0 ([9de6499](https://github.com/wmfs/asl-choice-processor/commit/9de6499))
* **deps-dev:** update semantic-release requirement ([941decb](https://github.com/wmfs/asl-choice-processor/commit/941decb))
* **deps-dev:** update semantic-release requirement ([bc2b54d](https://github.com/wmfs/asl-choice-processor/commit/bc2b54d))
* **deps-dev:** update semantic-release requirement ([1f06491](https://github.com/wmfs/asl-choice-processor/commit/1f06491))
* **deps-dev:** update semantic-release requirement ([bf00a16](https://github.com/wmfs/asl-choice-processor/commit/bf00a16))

# [1.8.0](https://github.com/wmfs/asl-choice-processor/compare/v1.7.0...v1.8.0) (2018-10-08)


### 🛠 Builds

* **deps:** update debug requirement from 4.0.1 to 4.1.0 ([f0e1e67](https://github.com/wmfs/asl-choice-processor/commit/f0e1e67))
* **deps-dev:** update chai requirement from 4.1.2 to 4.2.0 ([47ce78d](https://github.com/wmfs/asl-choice-processor/commit/47ce78d))
* **deps-dev:** update semantic-release requirement ([666ea84](https://github.com/wmfs/asl-choice-processor/commit/666ea84))
* **deps-dev:** update semantic-release requirement ([1ab95ec](https://github.com/wmfs/asl-choice-processor/commit/1ab95ec))

# [1.7.0](https://github.com/wmfs/asl-choice-processor/compare/v1.6.0...v1.7.0) (2018-09-12)


### 🛠 Builds

* **deps:** update lodash requirement from 4.17.10 to 4.17.11 ([0cc16b1](https://github.com/wmfs/asl-choice-processor/commit/0cc16b1))

# [1.6.0](https://github.com/wmfs/asl-choice-processor/compare/v1.5.0...v1.6.0) (2018-09-11)


### 🛠 Builds

* **deps:** update debug requirement from 4.0.0 to 4.0.1 ([a1e693e](https://github.com/wmfs/asl-choice-processor/commit/a1e693e))
* **deps-dev:** update [@semantic-release](https://github.com/semantic-release)/git requirement ([1320c3b](https://github.com/wmfs/asl-choice-processor/commit/1320c3b))
* **deps-dev:** update semantic-release requirement ([f2df56b](https://github.com/wmfs/asl-choice-processor/commit/f2df56b))

# [1.5.0](https://github.com/wmfs/asl-choice-processor/compare/v1.4.0...v1.5.0) (2018-09-11)


### 🛠 Builds

* **deps:** update debug requirement from 3.2.2 to 4.0.0 ([b86323a](https://github.com/wmfs/asl-choice-processor/commit/b86323a))

# [1.4.0](https://github.com/wmfs/asl-choice-processor/compare/v1.3.0...v1.4.0) (2018-09-11)


### 🛠 Builds

* **deps:** update debug requirement from 3.2.1 to 3.2.2 ([c084725](https://github.com/wmfs/asl-choice-processor/commit/c084725))

# [1.3.0](https://github.com/wmfs/asl-choice-processor/compare/v1.2.0...v1.3.0) (2018-09-11)


### 🛠 Builds

* **deps:** update debug requirement from 3.1.0 to 3.2.1 ([926442d](https://github.com/wmfs/asl-choice-processor/commit/926442d))
* **deps-dev:** update [@semantic-release](https://github.com/semantic-release)/git requirement from 7.0.1 to 7.0.2 ([8dc2422](https://github.com/wmfs/asl-choice-processor/commit/8dc2422))
* **deps-dev:** update [@semantic-release](https://github.com/semantic-release)/git requirement from 7.0.2 to 7.0.3 ([911d3a3](https://github.com/wmfs/asl-choice-processor/commit/911d3a3))
* **deps-dev:** update codecov requirement from 3.0.4 to 3.1.0 ([dc47f11](https://github.com/wmfs/asl-choice-processor/commit/dc47f11))
* **deps-dev:** update nyc requirement from 12.0.2 to 13.0.1 ([9e1cc85](https://github.com/wmfs/asl-choice-processor/commit/9e1cc85))
* **deps-dev:** update semantic-release requirement ([b763267](https://github.com/wmfs/asl-choice-processor/commit/b763267))
* **deps-dev:** update semantic-release requirement ([f1984b0](https://github.com/wmfs/asl-choice-processor/commit/f1984b0))
* **deps-dev:** update semantic-release requirement from 15.9.11 to 15.9.12 ([e994e6e](https://github.com/wmfs/asl-choice-processor/commit/e994e6e))
* **deps-dev:** update semantic-release requirement from 15.9.3 to 15.9.5 ([20905e4](https://github.com/wmfs/asl-choice-processor/commit/20905e4))
* **deps-dev:** update semantic-release requirement from 15.9.5 to 15.9.6 ([4a4d88e](https://github.com/wmfs/asl-choice-processor/commit/4a4d88e))
* **deps-dev:** update semantic-release requirement from 15.9.6 to 15.9.7 ([bb7469f](https://github.com/wmfs/asl-choice-processor/commit/bb7469f))
* **deps-dev:** update semantic-release requirement from 15.9.7 to 15.9.8 ([5ba8501](https://github.com/wmfs/asl-choice-processor/commit/5ba8501))
* **deps-dev:** update semantic-release requirement from 15.9.8 to 15.9.9 ([aeadad1](https://github.com/wmfs/asl-choice-processor/commit/aeadad1))
* **deps-dev:** update semantic-release requirement from 15.9.9 to 15.9.11 ([c34480e](https://github.com/wmfs/asl-choice-processor/commit/c34480e))
* **deps-dev:** update semantic-release requirement to 15.9.1 ([4ea7d25](https://github.com/wmfs/asl-choice-processor/commit/4ea7d25))
* **deps-dev:** update semantic-release requirement to 15.9.2 ([06b8413](https://github.com/wmfs/asl-choice-processor/commit/06b8413))
* **deps-dev:** update semantic-release requirement to 15.9.3 ([a1228dc](https://github.com/wmfs/asl-choice-processor/commit/a1228dc))
* **dev-deps:** Move to standard 12.0.1 ([5e3a1e5](https://github.com/wmfs/asl-choice-processor/commit/5e3a1e5))


### ♻️ Chores

* codecov: 3.0.3 -> 3.0.4 ([c8887bb](https://github.com/wmfs/asl-choice-processor/commit/c8887bb))

# [1.2.0](https://github.com/wmfs/asl-choice-processor/compare/v1.1.0...v1.2.0) (2018-07-19)


### ✨ Features

* added isUndefined choice ([31ebdbf](https://github.com/wmfs/asl-choice-processor/commit/31ebdbf))


### 🐛 Bug Fixes

* standard ([a943e4f](https://github.com/wmfs/asl-choice-processor/commit/a943e4f))


### 🛠 Builds

* **deps-dev:** update [@semantic-release](https://github.com/semantic-release)/changelog requirement to 2.1.2 ([030394a](https://github.com/wmfs/asl-choice-processor/commit/030394a))
* **deps-dev:** update [@semantic-release](https://github.com/semantic-release)/changelog requirement to 3.0.0 ([0ac4aa5](https://github.com/wmfs/asl-choice-processor/commit/0ac4aa5))
* **deps-dev:** update [@semantic-release](https://github.com/semantic-release)/git requirement to 6.0.2 ([381a6d9](https://github.com/wmfs/asl-choice-processor/commit/381a6d9))
* **deps-dev:** update [@semantic-release](https://github.com/semantic-release)/git requirement to 7.0.0 ([0ccbf6d](https://github.com/wmfs/asl-choice-processor/commit/0ccbf6d))
* **deps-dev:** update [@semantic-release](https://github.com/semantic-release)/git requirement to 7.0.1 ([4184102](https://github.com/wmfs/asl-choice-processor/commit/4184102))
* **deps-dev:** update semantic-release requirement to 15.7.2 ([1320700](https://github.com/wmfs/asl-choice-processor/commit/1320700))
* **deps-dev:** update semantic-release requirement to 15.8.0 ([220eac0](https://github.com/wmfs/asl-choice-processor/commit/220eac0))
* **deps-dev:** update semantic-release requirement to 15.8.1 ([cf795d6](https://github.com/wmfs/asl-choice-processor/commit/cf795d6))
* **package:** update commitizen config path ([5d92029](https://github.com/wmfs/asl-choice-processor/commit/5d92029))


### 📦 Code Refactoring

* update .gitignore ([5f1f6e5](https://github.com/wmfs/asl-choice-processor/commit/5f1f6e5))


### ⚙️ Continuous Integrations

* **.travis.yml:** use travis_retry function ([0ccf961](https://github.com/wmfs/asl-choice-processor/commit/0ccf961))
* **package:** add commit analyzer plugin config ([50e70f8](https://github.com/wmfs/asl-choice-processor/commit/50e70f8))
* **semantic-release:** update devDependancy scope after change in Dependabot ([61af1e2](https://github.com/wmfs/asl-choice-processor/commit/61af1e2))
* remove deps-dev scoping ([cfcce81](https://github.com/wmfs/asl-choice-processor/commit/cfcce81))
