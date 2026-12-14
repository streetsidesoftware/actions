# Changelog

## [1.7.2](https://github.com/streetsidesoftware/actions/compare/v1.7.1...v1.7.2) (2026-12-14)


### Updates and Bug Fixes

* apply the pnpm release age only to the self-update ([#482](https://github.com/streetsidesoftware/actions/issues/482)) ([8aac5a5](https://github.com/streetsidesoftware/actions/commit/8aac5a51ef9669df695768885ef53123a12562ab))
* bump actions/create-github-app-token from 3.3.0 to 3.4.0 in /.github/actions/github-app-token in the action-dependencies-version group across 1 directory ([#492](https://github.com/streetsidesoftware/actions/issues/492)) ([b0137c1](https://github.com/streetsidesoftware/actions/commit/b0137c1b8cfde30cdd5858063617611e36baaec8))
* bump dsanders11/json-schema-validate-action from 2.1.0 to 2.2.0 ([#491](https://github.com/streetsidesoftware/actions/issues/491)) ([1808053](https://github.com/streetsidesoftware/actions/commit/180805349563c07c23688f178b41d981f5b537cd))
* bump peter-evans/create-pull-request from 8.1.2 to 8.1.3 in /.github/actions/pr in the action-dependencies-version group across 1 directory ([#485](https://github.com/streetsidesoftware/actions/issues/485)) ([5a8c258](https://github.com/streetsidesoftware/actions/commit/5a8c25871d65353ca9db8f76578d0c1016ad1579))


### Code Refactoring

* use @streetsidesoftware/github-action-toolkit in update-dependabot-github-actions ([#483](https://github.com/streetsidesoftware/actions/issues/483)) ([4b5f8b0](https://github.com/streetsidesoftware/actions/commit/4b5f8b07349c260a6e4d5e7cf15bcff9b7189199))

## [1.7.1](https://github.com/streetsidesoftware/actions/compare/v1.7.0...v1.7.1) (2026-11-10)


### Updates and Bug Fixes

* pin create-pull-request by commit SHA in the pr action ([#477](https://github.com/streetsidesoftware/actions/issues/477)) ([bd45bb3](https://github.com/streetsidesoftware/actions/commit/bd45bb3bbfb03fb994250354dccad3fdd467ecfe))

## [1.7.0](https://github.com/streetsidesoftware/actions/compare/v1.6.27...v1.7.0) (2026-11-10)


### Features

* make the Update PNPM workflow callable from other repos ([#476](https://github.com/streetsidesoftware/actions/issues/476)) ([3c56812](https://github.com/streetsidesoftware/actions/commit/3c5681266a607c9d156731f9a7bf06342edc55c9))
* update-dependabot-github-actions converts entries to directories globs ([#467](https://github.com/streetsidesoftware/actions/issues/467)) ([ef73da5](https://github.com/streetsidesoftware/actions/commit/ef73da543e13fc7a88dc435fafd07e85cb5a7927))


### Updates and Bug Fixes

* build update-dependabot-github-actions with tsdown as an ES module ([#469](https://github.com/streetsidesoftware/actions/issues/469)) ([ae38a9e](https://github.com/streetsidesoftware/actions/commit/ae38a9e456bade3b06a94dfe52bc1b8b46543928))
* bump inject-markdown from 5.0.3 to 6.3.0 ([#460](https://github.com/streetsidesoftware/actions/issues/460)) ([58a9d50](https://github.com/streetsidesoftware/actions/commit/58a9d5057a71ce0e482e854821d2c3a03b211a19))
* bump minimatch from 9.0.9 to 11.0.5 ([#461](https://github.com/streetsidesoftware/actions/issues/461)) ([da465ed](https://github.com/streetsidesoftware/actions/commit/da465edca9a1ffd861f4a04649580490cf37f3b9))
* bump the action-dependencies-version group across 1 directory with 2 updates ([#463](https://github.com/streetsidesoftware/actions/issues/463)) ([4199a18](https://github.com/streetsidesoftware/actions/commit/4199a1867a72307d5958656a6999e8d23e995278))
* bump the action-dependencies-version group across 2 directories with 2 updates ([#468](https://github.com/streetsidesoftware/actions/issues/468)) ([c00e995](https://github.com/streetsidesoftware/actions/commit/c00e99539f92b77b59818865ea7835ac4c57794c))
* drop @actions/core from update-dependabot-github-actions ([#472](https://github.com/streetsidesoftware/actions/issues/472)) ([f1c4c1d](https://github.com/streetsidesoftware/actions/commit/f1c4c1d4939327361995bef64e454545340ef160))
* parse arguments with node:util parseArgs instead of nopt ([#471](https://github.com/streetsidesoftware/actions/issues/471)) ([b56fc3e](https://github.com/streetsidesoftware/actions/commit/b56fc3e07592351e7398f650d9d474f039ad61af))
* run update-dependabot-github-actions on Node 24 and use fs.glob ([#465](https://github.com/streetsidesoftware/actions/issues/465)) ([9f7bd3c](https://github.com/streetsidesoftware/actions/commit/9f7bd3cc04fd3e2e2afc9456706958fb9f3ebbe5))

## [1.6.27](https://github.com/streetsidesoftware/actions/compare/v1.6.26...v1.6.27) (2026-09-13)


### Updates and Bug Fixes

* bump inject-markdown from 5.0.2 to 5.0.3 ([#445](https://github.com/streetsidesoftware/actions/issues/445)) ([e185fde](https://github.com/streetsidesoftware/actions/commit/e185fdea537a32e5fea716645c77deb6d2e2e777))
* bump pnpm/action-setup from 6.0.10 to 6.1.0 in /public/setup-node-pnpm in the action-dependencies-version group across 1 directory ([#448](https://github.com/streetsidesoftware/actions/issues/448)) ([e7a1a54](https://github.com/streetsidesoftware/actions/commit/e7a1a54452d88ab2b16099b9938c0e70b0c570bb))

## [1.6.26](https://github.com/streetsidesoftware/actions/compare/v1.6.25...v1.6.26) (2026-08-26)


### Updates and Bug Fixes

* bump actions/checkout from 6.0.2 to 7.0.1 ([#432](https://github.com/streetsidesoftware/actions/issues/432)) ([f3a42c9](https://github.com/streetsidesoftware/actions/commit/f3a42c92917f906b020d4fef211944a24b0d4183))
* bump actions/create-github-app-token from 2.2.1 to 3.0.0 in /.github/actions/github-app-token in the action-dependencies-version group across 1 directory ([#393](https://github.com/streetsidesoftware/actions/issues/393)) ([0b3f93f](https://github.com/streetsidesoftware/actions/commit/0b3f93fcb839bcc3e5b6e3ab935f0bbe2f1d2919))
* bump actions/setup-node from 6.2.0 to 6.3.0 in /public/setup-node-pnpm in the action-dependencies-version group across 1 directory ([#386](https://github.com/streetsidesoftware/actions/issues/386)) ([bb8007c](https://github.com/streetsidesoftware/actions/commit/bb8007c5d7f329cf8499850b16b210b26aa480e4))
* bump dsanders11/json-schema-validate-action from 2.0.0 to 2.1.0 ([#434](https://github.com/streetsidesoftware/actions/issues/434)) ([53cdaa2](https://github.com/streetsidesoftware/actions/commit/53cdaa22ea1448a726f34c77179f963dd69b9a81))
* bump inject-markdown from 4.0.0 to 5.0.2 ([#439](https://github.com/streetsidesoftware/actions/issues/439)) ([56d2675](https://github.com/streetsidesoftware/actions/commit/56d26756233bd151c7faf72c48edf179222108a0))
* bump nopt from 9.0.0 to 10.0.1 ([#421](https://github.com/streetsidesoftware/actions/issues/421)) ([e23c40d](https://github.com/streetsidesoftware/actions/commit/e23c40d892ffbaf6f79279161388c6902c1c4b29))
* bump pnpm/action-setup from 4.2.0 to 4.3.0 in /public/setup-node-pnpm in the action-dependencies-version group across 1 directory ([#388](https://github.com/streetsidesoftware/actions/issues/388)) ([41f5011](https://github.com/streetsidesoftware/actions/commit/41f501192f7ee927e7ed65ebac9daf65921c8105))
* bump pnpm/action-setup from 4.3.0 to 4.4.0 in /public/setup-node-pnpm in the action-dependencies-version group across 1 directory ([#392](https://github.com/streetsidesoftware/actions/issues/392)) ([8094594](https://github.com/streetsidesoftware/actions/commit/8094594c773cbd03111454e13e07284accd744ee))
* bump pnpm/action-setup from 6.0.9 to 6.0.10 in /public/setup-node-pnpm in the action-dependencies-version group across 1 directory ([#436](https://github.com/streetsidesoftware/actions/issues/436)) ([0218882](https://github.com/streetsidesoftware/actions/commit/0218882fd2e58672ecd9c55d5f8ee9fbec61daf5))
* bump streetsidesoftware/cspell-action from 8 to 9 ([#438](https://github.com/streetsidesoftware/actions/issues/438)) ([ac9b16a](https://github.com/streetsidesoftware/actions/commit/ac9b16a61192fc97e94aa46e109d8fbc4c7adccc))
* bump the action-dependencies-version group across 1 directory with 2 updates ([#431](https://github.com/streetsidesoftware/actions/issues/431)) ([6249bef](https://github.com/streetsidesoftware/actions/commit/6249befc9317f0d15d2e5bd6284039f13026e838))
* bump the action-dependencies-version group across 2 directories with 3 updates ([#415](https://github.com/streetsidesoftware/actions/issues/415)) ([3a08b2e](https://github.com/streetsidesoftware/actions/commit/3a08b2e8023acc80785b23bdd807bdb787d34ac4))
* bump the action-dependencies-version group across 4 directories with 4 updates ([#401](https://github.com/streetsidesoftware/actions/issues/401)) ([0b567b2](https://github.com/streetsidesoftware/actions/commit/0b567b22de54211c426073a10ddacde2d364e23a))

## [1.6.25](https://github.com/streetsidesoftware/actions/compare/v1.6.24...v1.6.25) (2026-02-08)


### Updates and Bug Fixes

* bump the action-dependencies-version group across 2 directories with 2 updates ([#371](https://github.com/streetsidesoftware/actions/issues/371)) ([448d262](https://github.com/streetsidesoftware/actions/commit/448d2628d05894bedc50b64097cd6d561158420e))

## [1.6.24](https://github.com/streetsidesoftware/actions/compare/v1.6.23...v1.6.24) (2025-12-10)


### Updates and Bug Fixes

* bump actions/create-github-app-token from 2.2.0 to 2.2.1 in /.github/actions/github-app-token ([#340](https://github.com/streetsidesoftware/actions/issues/340)) ([36af952](https://github.com/streetsidesoftware/actions/commit/36af9528fad5c44bd3fa347fc0fba89948f01c77))
* bump actions/create-github-app-token from 2.2.0 to 2.2.1 in /.github/actions/github-app-token ([#353](https://github.com/streetsidesoftware/actions/issues/353)) ([33693cb](https://github.com/streetsidesoftware/actions/commit/33693cb6739112edfc43229433d80e8f3b99988b))
* bump actions/setup-node from 6.0.0 to 6.1.0 in /public/setup-node-pnpm ([#336](https://github.com/streetsidesoftware/actions/issues/336)) ([7ee99ab](https://github.com/streetsidesoftware/actions/commit/7ee99abf2db703ae92b6eca5bd2ab67b76ed9ad5))
* bump peter-evans/create-pull-request from 7.0.9 to 7.0.11 in /.github/actions/pr ([#339](https://github.com/streetsidesoftware/actions/issues/339)) ([c7b5fbf](https://github.com/streetsidesoftware/actions/commit/c7b5fbf363a008bcf836e81f8c81bbd6ab46621f))

## [1.6.23](https://github.com/streetsidesoftware/actions/compare/v1.6.22...v1.6.23) (2025-11-27)


### Updates and Bug Fixes

* bump actions/create-github-app-token from 2.1.4 to 2.2.0 in /.github/actions/github-app-token ([#329](https://github.com/streetsidesoftware/actions/issues/329)) ([73840d2](https://github.com/streetsidesoftware/actions/commit/73840d2af8faa56bca2a0d6b53f7c77c031c6472))
* bump peter-evans/create-pull-request from 7.0.8 to 7.0.9 in /.github/actions/pr ([#328](https://github.com/streetsidesoftware/actions/issues/328)) ([852704f](https://github.com/streetsidesoftware/actions/commit/852704fd314cc6db1ec071400a2c2f7b2eccd65b))

## [1.6.22](https://github.com/streetsidesoftware/actions/compare/v1.6.21...v1.6.22) (2025-11-16)


### Updates and Bug Fixes

* Make sure PRs are signed ([#320](https://github.com/streetsidesoftware/actions/issues/320)) ([4d07444](https://github.com/streetsidesoftware/actions/commit/4d07444c105b0024f6091e3b7904572531058c52))

## [1.6.21](https://github.com/streetsidesoftware/actions/compare/v1.6.20...v1.6.21) (2025-11-07)


### Updates and Bug Fixes

* bump actions/setup-node from 5.0.0 to 6.0.0 in /public/setup-node-pnpm ([#308](https://github.com/streetsidesoftware/actions/issues/308)) ([87db60e](https://github.com/streetsidesoftware/actions/commit/87db60edfdf2618a5a870ee8e8eb9dd97791e356))
* bump pnpm/action-setup from 4.1.0 to 4.2.0 in /public/setup-node-pnpm ([#306](https://github.com/streetsidesoftware/actions/issues/306)) ([a95b7db](https://github.com/streetsidesoftware/actions/commit/a95b7dbfd4f7f9491df443684aafe29439f1b631))
* move to actions/create-github-app-token ([0508454](https://github.com/streetsidesoftware/actions/commit/0508454650e009d54f4a47600e0c4b9fcb5d2836))

## [1.6.20](https://github.com/streetsidesoftware/actions/compare/v1.6.19...v1.6.20) (2025-09-07)


### Updates and Bug Fixes

* bump actions/github-script from 7 to 8 in /public/read-file ([#296](https://github.com/streetsidesoftware/actions/issues/296)) ([2bc40b1](https://github.com/streetsidesoftware/actions/commit/2bc40b1475a3d512a964c3c90362ada70596b4d3))
* bump actions/setup-node from 4.4.0 to 5.0.0 in /public/setup-node-pnpm ([#295](https://github.com/streetsidesoftware/actions/issues/295)) ([8147c27](https://github.com/streetsidesoftware/actions/commit/8147c275ead7b1ec2e137b3d3dd515148764247c))

## [1.6.19](https://github.com/streetsidesoftware/actions/compare/v1.6.18...v1.6.19) (2025-04-20)


### Updates and Bug Fixes

* bump actions/setup-node from 4.2.0 to 4.3.0 in /public/setup-node-pnpm ([#252](https://github.com/streetsidesoftware/actions/issues/252)) ([4d45091](https://github.com/streetsidesoftware/actions/commit/4d45091ab10cdd7eab697c1ff5bc108a00b03909))
* bump actions/setup-node from 4.3.0 to 4.4.0 in /public/setup-node-pnpm ([#264](https://github.com/streetsidesoftware/actions/issues/264)) ([6f4e1de](https://github.com/streetsidesoftware/actions/commit/6f4e1de2ce9ea274f84d665c13a965011531ce5e))

## [1.6.18](https://github.com/streetsidesoftware/actions/compare/v1.6.17...v1.6.18) (2025-03-05)


### Updates and Bug Fixes

* bump peter-evans/create-pull-request from 7.0.7 to 7.0.8 in /.github/actions/pr ([#245](https://github.com/streetsidesoftware/actions/issues/245)) ([484623d](https://github.com/streetsidesoftware/actions/commit/484623d779d690baab813509d7aea6c96373c972))
* Pass the node version to setup-node-pnpm ([f65c97a](https://github.com/streetsidesoftware/actions/commit/f65c97ad9885e5bb401bf2a57be5687b3c22b3f9))
* Use the default node version from setup-node-pnpm ([904fc8f](https://github.com/streetsidesoftware/actions/commit/904fc8f0c73c1fe2ac2e3521d2ae5640ed21e31a))

## [1.6.17](https://github.com/streetsidesoftware/actions/compare/v1.6.16...v1.6.17) (2025-03-01)


### Updates and Bug Fixes

* Add enable corepack for pnpm ([#236](https://github.com/streetsidesoftware/actions/issues/236)) ([b376edb](https://github.com/streetsidesoftware/actions/commit/b376edba8fe4622fd4bfdd65a2ae3b5162712e3c))
* publish ([25c0b0e](https://github.com/streetsidesoftware/actions/commit/25c0b0e0f5d61441f352035731b649f0320c3c7e))

## [1.6.16](https://github.com/streetsidesoftware/actions/compare/v1.6.15...v1.6.16) (2025-03-01)


### Updates and Bug Fixes

* bump actions/setup-node from 4.1.0 to 4.2.0 in /public/setup-node-pnpm ([#225](https://github.com/streetsidesoftware/actions/issues/225)) ([15d7a80](https://github.com/streetsidesoftware/actions/commit/15d7a80b5e936ba0c87bbe724c0665233d359381))
* bump peter-evans/create-pull-request from 7.0.6 to 7.0.7 in /.github/actions/pr ([#233](https://github.com/streetsidesoftware/actions/issues/233)) ([cdce48b](https://github.com/streetsidesoftware/actions/commit/cdce48bb8df1e64f8c3f6b751082db684da3f5f6))
* bump pnpm/action-setup from 4.0.0 to 4.1.0 in /public/setup-node-pnpm ([#227](https://github.com/streetsidesoftware/actions/issues/227)) ([a382e7f](https://github.com/streetsidesoftware/actions/commit/a382e7f7424ae1414c7ab0945404d33a7b23416b))

## [1.6.15](https://github.com/streetsidesoftware/actions/compare/v1.6.14...v1.6.15) (2025-01-15)


### Updates and Bug Fixes

* bump peter-evans/create-pull-request from 7.0.5 to 7.0.6 in /.github/actions/pr ([#214](https://github.com/streetsidesoftware/actions/issues/214)) ([0900d6b](https://github.com/streetsidesoftware/actions/commit/0900d6bf971056fa86471d66e9c6b406def4c519))

## [1.6.14](https://github.com/streetsidesoftware/actions/compare/v1.6.13...v1.6.14) (2024-10-29)


### Updates and Bug Fixes

* bump actions/setup-node from 4.0.4 to 4.1.0 in /public/setup-node-pnpm ([#200](https://github.com/streetsidesoftware/actions/issues/200)) ([9e3440b](https://github.com/streetsidesoftware/actions/commit/9e3440b56fd05ae669742cc46d3afb91c3950520))

## [1.6.13](https://github.com/streetsidesoftware/actions/compare/v1.6.12...v1.6.13) (2024-09-29)


### Updates and Bug Fixes

* bump actions/setup-node from 4.0.3 to 4.0.4 in /public/setup-node-pnpm ([#192](https://github.com/streetsidesoftware/actions/issues/192)) ([193728d](https://github.com/streetsidesoftware/actions/commit/193728d46b4587bee4656ec2de7f7753cfac5b05))
* bump peter-evans/create-pull-request from 7.0.1 to 7.0.5 in /.github/actions/pr ([#191](https://github.com/streetsidesoftware/actions/issues/191)) ([26ee36d](https://github.com/streetsidesoftware/actions/commit/26ee36d7f2ff83fe33aafb2e7d42485077a044c9))

## [1.6.12](https://github.com/streetsidesoftware/actions/compare/v1.6.11...v1.6.12) (2024-09-06)


### Updates and Bug Fixes

* bump peter-evans/create-pull-request from 6.1.0 to 7.0.1 in /.github/actions/pr ([#186](https://github.com/streetsidesoftware/actions/issues/186)) ([af80375](https://github.com/streetsidesoftware/actions/commit/af803752f9d73c3f855ae4de08509bd02b44174a))

## [1.6.11](https://github.com/streetsidesoftware/actions/compare/v1.6.10...v1.6.11) (2024-07-22)


### Updates and Bug Fixes

* bump actions/setup-node from 4.0.2 to 4.0.3 in /public/setup-node-pnpm ([#169](https://github.com/streetsidesoftware/actions/issues/169)) ([de9a38e](https://github.com/streetsidesoftware/actions/commit/de9a38e86cace315c2a6ee5868c0cc1571ffc1f8))

## [1.6.10](https://github.com/streetsidesoftware/actions/compare/v1.6.9...v1.6.10) (2024-07-02)


### Updates and Bug Fixes

* bump peter-evans/create-pull-request from 6.0.5 to 6.1.0 in /.github/actions/pr ([#154](https://github.com/streetsidesoftware/actions/issues/154)) ([60dd113](https://github.com/streetsidesoftware/actions/commit/60dd113575d89dc7b601f6ce3e7962396cd17d93))

## [1.6.9](https://github.com/streetsidesoftware/actions/compare/v1.6.8...v1.6.9) (2024-05-10)


### Updates and Bug Fixes

* bump peter-evans/create-pull-request from 6.0.3 to 6.0.5 in /.github/actions/pr ([#131](https://github.com/streetsidesoftware/actions/issues/131)) ([164705f](https://github.com/streetsidesoftware/actions/commit/164705f3c8b5b2c54cae2111f01d4016152ad181))
* bump pnpm/action-setup from 3.0.0 to 4.0.0 in /public/setup-node-pnpm ([#135](https://github.com/streetsidesoftware/actions/issues/135)) ([d4002b7](https://github.com/streetsidesoftware/actions/commit/d4002b7833dd20215f03ce09bfd95de56bd5c211))

## [1.6.8](https://github.com/streetsidesoftware/actions/compare/v1.6.7...v1.6.8) (2024-04-13)


### Updates and Bug Fixes

* bump peter-evans/create-pull-request from 6.0.2 to 6.0.3 in /.github/actions/pr ([#127](https://github.com/streetsidesoftware/actions/issues/127)) ([865e237](https://github.com/streetsidesoftware/actions/commit/865e237c41ef2aac69e382326e617725087e37bc))

## [1.6.7](https://github.com/streetsidesoftware/actions/compare/v1.6.6...v1.6.7) (2024-03-16)


### Updates and Bug Fixes

* bump peter-evans/create-pull-request from 6.0.1 to 6.0.2 in /.github/actions/pr ([#121](https://github.com/streetsidesoftware/actions/issues/121)) ([52975e8](https://github.com/streetsidesoftware/actions/commit/52975e8b6e3592a2b707c528845b2b34053d7e23))

## [1.6.6](https://github.com/streetsidesoftware/actions/compare/v1.6.5...v1.6.6) (2024-02-29)


### Updates and Bug Fixes

* bump peter-evans/create-pull-request from 6.0.0 to 6.0.1 in /.github/actions/pr ([#115](https://github.com/streetsidesoftware/actions/issues/115)) ([37b5eb9](https://github.com/streetsidesoftware/actions/commit/37b5eb9618bdaff1a5b8eb8dd7a0cfcf8eaf1dbe))

## [1.6.5](https://github.com/streetsidesoftware/actions/compare/v1.6.4...v1.6.5) (2024-02-27)


### Updates and Bug Fixes

* Add read-file action ([#107](https://github.com/streetsidesoftware/actions/issues/107)) ([80c1a32](https://github.com/streetsidesoftware/actions/commit/80c1a325954ac7ee1fe76c5c8f26f0231abf13a4))
* bump actions/github-script from 3 to 7 in /public/read-file ([#112](https://github.com/streetsidesoftware/actions/issues/112)) ([cd4a487](https://github.com/streetsidesoftware/actions/commit/cd4a4877f3255ea09743725185b64ef6aa28e09e))

## [1.6.4](https://github.com/streetsidesoftware/actions/compare/v1.6.3...v1.6.4) (2024-02-14)


### Updates and Bug Fixes

* Nest the diff deeper. ([#100](https://github.com/streetsidesoftware/actions/issues/100)) ([036b69e](https://github.com/streetsidesoftware/actions/commit/036b69e8bf0c7a1c251644151dab93752da3f466))

## [1.6.3](https://github.com/streetsidesoftware/actions/compare/v1.6.2...v1.6.3) (2024-02-14)


### Updates and Bug Fixes

* Export PR title ([#97](https://github.com/streetsidesoftware/actions/issues/97)) ([e5d9f41](https://github.com/streetsidesoftware/actions/commit/e5d9f4129a35484b0a431f83d657228c92f2e639))

## [1.6.2](https://github.com/streetsidesoftware/actions/compare/v1.6.1...v1.6.2) (2024-02-09)


### Updates and Bug Fixes

* bump actions/setup-node from 4.0.0 to 4.0.2 in /public/setup-node-pnpm ([#93](https://github.com/streetsidesoftware/actions/issues/93)) ([ac3a4c4](https://github.com/streetsidesoftware/actions/commit/ac3a4c4f1dff43a5b95e0a865810f3ea900c03ed))
* bump peter-evans/create-pull-request from 5.0.2 to 6.0.0 in /.github/actions/pr ([#91](https://github.com/streetsidesoftware/actions/issues/91)) ([51e1575](https://github.com/streetsidesoftware/actions/commit/51e1575852def9c75b6e38653b56bbee652ab084))
* bump pnpm/action-setup from 2.4.0 to 3.0.0 in /public/setup-node-pnpm ([#94](https://github.com/streetsidesoftware/actions/issues/94)) ([df91e0f](https://github.com/streetsidesoftware/actions/commit/df91e0f1d064bd9ea145508fab917479f2235e9b))

## [1.6.1](https://github.com/streetsidesoftware/actions/compare/v1.6.0...v1.6.1) (2023-12-11)


### Updates and Bug Fixes

* bump actions/setup-node from 3.8.1 to 4.0.0 in /public/setup-node-pnpm ([#72](https://github.com/streetsidesoftware/actions/issues/72)) ([90c16d8](https://github.com/streetsidesoftware/actions/commit/90c16d88fc8bfb09c4986691f57270a76dc135d0))

## [1.6.0](https://github.com/streetsidesoftware/actions/compare/v1.5.0...v1.6.0) (2023-10-18)


### Features

* Add an action to create a PR Body ([#64](https://github.com/streetsidesoftware/actions/issues/64)) ([bd2837f](https://github.com/streetsidesoftware/actions/commit/bd2837f4966a884328a75bb1ac9c1890ef5559ae))

## [1.5.0](https://github.com/streetsidesoftware/actions/compare/v1.4.0...v1.5.0) (2023-10-18)


### Features

* Add diff action ([#58](https://github.com/streetsidesoftware/actions/issues/58)) ([438e14e](https://github.com/streetsidesoftware/actions/commit/438e14e0924267db8108659c50188e85d9456bb4))

## [1.4.0](https://github.com/streetsidesoftware/actions/compare/v1.3.0...v1.4.0) (2023-09-22)


### Features

* Add action setup-node-pnpm ([#39](https://github.com/streetsidesoftware/actions/issues/39)) ([5a29ebe](https://github.com/streetsidesoftware/actions/commit/5a29ebefff78d1bd12ffc7d3111776faf6d13196))


### Updates and Bug Fixes

* Make sure the defaults do not block searching. ([#42](https://github.com/streetsidesoftware/actions/issues/42)) ([b2f3252](https://github.com/streetsidesoftware/actions/commit/b2f3252e02e3853dd470e1ea8110e4768b761719))
* support adding a prefix ([#45](https://github.com/streetsidesoftware/actions/issues/45)) ([81f0d27](https://github.com/streetsidesoftware/actions/commit/81f0d2758a709b466cf119a85d4aa9f1af0a49f9))

## [1.3.0](https://github.com/streetsidesoftware/actions/compare/v1.2.0...v1.3.0) (2023-09-22)


### Features

* Release Update Dependabot GitHub Actions ([#37](https://github.com/streetsidesoftware/actions/issues/37)) ([7ef784b](https://github.com/streetsidesoftware/actions/commit/7ef784b49332a4b876c011e0110ef6fd6f887c38))


### Bug Fixes

* Add action to update dependabot.yml ([#30](https://github.com/streetsidesoftware/actions/issues/30)) ([b236bbb](https://github.com/streetsidesoftware/actions/commit/b236bbb508b685ff2d24e8df1abb1294a28bf521))
* Use the summary in pull requests. ([#35](https://github.com/streetsidesoftware/actions/issues/35)) ([f372a38](https://github.com/streetsidesoftware/actions/commit/f372a384ebf405c8c58237e67e9b41550a03a24e))
* write to dependabot.yml file. ([7aae0e6](https://github.com/streetsidesoftware/actions/commit/7aae0e637afbd9c789aee59982849d6e5c81ae6e))

## [1.2.0](https://github.com/streetsidesoftware/actions/compare/v1.1.1...v1.2.0) (2023-09-04)


### Features

* Move all public actions under `public` ([#22](https://github.com/streetsidesoftware/actions/issues/22)) ([23fb45f](https://github.com/streetsidesoftware/actions/commit/23fb45fd317f7549b1621e603101341312e43740))

## [1.1.1](https://github.com/streetsidesoftware/actions/compare/v1.1.0...v1.1.1) (2023-09-04)


### Bug Fixes

* Move actions under public ([#20](https://github.com/streetsidesoftware/actions/issues/20)) ([a7cc8d5](https://github.com/streetsidesoftware/actions/commit/a7cc8d57346d52e02c1fcad4a47f728b6b3e0eca))

## [1.1.0](https://github.com/streetsidesoftware/actions/compare/v1.0.0...v1.1.0) (2023-09-04)


### Features

* Add action to check if dirty ([#8](https://github.com/streetsidesoftware/actions/issues/8)) ([54d00de](https://github.com/streetsidesoftware/actions/commit/54d00de5c6fe144f1ff437c171ed4263ae2e8be3))


### Bug Fixes

* Add Update workflow and add examples ([#4](https://github.com/streetsidesoftware/actions/issues/4)) ([979692c](https://github.com/streetsidesoftware/actions/commit/979692c63151b74a8b0970083c089c128d714d06))
* fix dirty ([#10](https://github.com/streetsidesoftware/actions/issues/10)) ([31ca4d6](https://github.com/streetsidesoftware/actions/commit/31ca4d66b865aba36cd8661f7917d1e0ec17e4d3))

## 1.0.0 (2023-09-04)


### Miscellaneous Chores

* release 1.0.0 ([faf39f1](https://github.com/streetsidesoftware/actions/commit/faf39f17fa9f829e110717ceadc6da4d5f98dd45))
