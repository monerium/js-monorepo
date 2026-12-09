# Changelog

## [2.6.0](https://github.com/monerium/js-monorepo/compare/openapi-v2.5.0...openapi-v2.6.0) (2026-12-09)


### Features

* add review state to profile and verification states ([#218](https://github.com/monerium/js-monorepo/issues/218)) ([cc9b54a](https://github.com/monerium/js-monorepo/commit/cc9b54a9bd30fd7e45b8447f3b221df8a5f8c890))
* **emoney:** clarify supportingDocumentId exemption ([#230](https://github.com/monerium/js-monorepo/issues/230)) ([b03c791](https://github.com/monerium/js-monorepo/commit/b03c791cfd6518cd97c7d21c8afa0628a41bbaa6))
* **kyc:** add own account exemption ([#228](https://github.com/monerium/js-monorepo/issues/228)) ([de6e0e3](https://github.com/monerium/js-monorepo/commit/de6e0e36f9f3bd099df53f9dc0f332d4baf5a79a))
* **notifications:** deactivation reason ([#229](https://github.com/monerium/js-monorepo/issues/229)) ([a60fe78](https://github.com/monerium/js-monorepo/commit/a60fe78203e756e4eef1605a997cf5db886fc934))


### Documentation

* **developer:** add draft disclaimers to Sumsub corporate KYB sharing ([#237](https://github.com/monerium/js-monorepo/issues/237)) ([15c7336](https://github.com/monerium/js-monorepo/commit/15c733602bf2e3050fd01d1907ad4b5bc03d2ddb))
* **developer:** add FAQ for deactivated webhook subscriptions ([#250](https://github.com/monerium/js-monorepo/issues/250)) ([874de27](https://github.com/monerium/js-monorepo/commit/874de2796473c5e94cb0cf8f79afcdf0d1359574))
* **developer:** KYB guide updates ([#235](https://github.com/monerium/js-monorepo/issues/235)) ([0a53b5e](https://github.com/monerium/js-monorepo/commit/0a53b5e846c5f8f1827fe92acf3c3d44631c928e))
* **developer:** mark sumsub corporate sharing as sandbox preview ([#242](https://github.com/monerium/js-monorepo/issues/242)) ([7091532](https://github.com/monerium/js-monorepo/commit/709153241d53331a5d67fb2d21234f3521caccc4))
* **developer:** Sumsub KYB sharing and verification levels ([#236](https://github.com/monerium/js-monorepo/issues/236)) ([bf16a4c](https://github.com/monerium/js-monorepo/commit/bf16a4c20b05b0b38f9a0b333273e047fd900750))
* **kyb:** remove sandbox-preview disclaimers for KYB Sharing ([#252](https://github.com/monerium/js-monorepo/issues/252)) ([21a084b](https://github.com/monerium/js-monorepo/commit/21a084bd5cdd5f95ed3db20654f707cb2491e195))
* **openapi:** split order placement by kind and document issue orders ([#224](https://github.com/monerium/js-monorepo/issues/224)) ([8c1a1a9](https://github.com/monerium/js-monorepo/commit/8c1a1a9901ef304196513d2abf85225f5079c974))
* **profiles:** make corporate countryState optional, email and phone required ([#245](https://github.com/monerium/js-monorepo/issues/245)) ([3a5275f](https://github.com/monerium/js-monorepo/commit/3a5275f384e984268b5e9062cdb9ec5b9977f845))
* **webhooks:** document reactivating deactivated subscriptions ([#247](https://github.com/monerium/js-monorepo/issues/247)) ([e73f9a2](https://github.com/monerium/js-monorepo/commit/e73f9a202e813e4ca035735ad3ac4f9503386463))


### Miscellaneous

* close profile endpoint ([#220](https://github.com/monerium/js-monorepo/issues/220)) ([147de08](https://github.com/monerium/js-monorepo/commit/147de08149e6fb084edfd0c8b30ae83d40a4f4ae))
* **openapi:** add order payment details endpoint ([#219](https://github.com/monerium/js-monorepo/issues/219)) ([5ade196](https://github.com/monerium/js-monorepo/commit/5ade1961fe32e09f4dea20b290115b9f041ac34d))
* placed state missing on orders filter ([74bee3b](https://github.com/monerium/js-monorepo/commit/74bee3be6da258e97aadf0525156bae48d3cbe69))
* revert order payments ([2cbe531](https://github.com/monerium/js-monorepo/commit/2cbe5311aabfdd7946a1e470ddad0fdd815231fc))

## [2.5.0](https://github.com/monerium/js-monorepo/compare/openapi-v2.4.0...openapi-v2.5.0) (2026-08-19)


### Features

* payments for order endpoint ([#205](https://github.com/monerium/js-monorepo/issues/205)) ([4715d6b](https://github.com/monerium/js-monorepo/commit/4715d6b3778ee91e26ee2cab858eae26ad4f3ee0))


### Documentation

* **openapi:** document profile.error webhook ([#206](https://github.com/monerium/js-monorepo/issues/206)) ([f53c91b](https://github.com/monerium/js-monorepo/commit/f53c91b8f3816f6155ceb397b55987c4363e85ab))
* **openapi:** fix profile.error webhook summary title ([#212](https://github.com/monerium/js-monorepo/issues/212)) ([28e0b2d](https://github.com/monerium/js-monorepo/commit/28e0b2de5630b3a7ab02b0346ab5728a092df9c5))

## [2.4.0](https://github.com/monerium/js-monorepo/compare/openapi-v2.3.1...openapi-v2.4.0) (2026-07-28)


### Features

* **docs:** add phone and email to the documentation for personal details ([#198](https://github.com/monerium/js-monorepo/issues/198)) ([e5063a4](https://github.com/monerium/js-monorepo/commit/e5063a4aca6e4faaad5350476bf861b7c19cb8d9))
* **kyc:** add documents to verifications, align facialSimilarityMotion kind with internal value ([46f1bfd](https://github.com/monerium/js-monorepo/commit/46f1bfd60fb110bbd8211f38d7dc5c774eacfef0))
* **kyc:** rename profile state submitted to pending ([#190](https://github.com/monerium/js-monorepo/issues/190)) ([b94549c](https://github.com/monerium/js-monorepo/commit/b94549c58fe6727999ceb9e93fc92d855107deee))
* **kyc:** tax fields ([#191](https://github.com/monerium/js-monorepo/issues/191)) ([13dbc70](https://github.com/monerium/js-monorepo/commit/13dbc70602d86842d8a13f0cf9e8faa5d2ac84d4))
* **swap:** direct swap docs ([#193](https://github.com/monerium/js-monorepo/issues/193)) ([abc13d4](https://github.com/monerium/js-monorepo/commit/abc13d408a2d1c72c6618d99966cbec8b2a321c1))
* **swap:** update docs to buy/sell terminology ([#204](https://github.com/monerium/js-monorepo/issues/204)) ([00d5f43](https://github.com/monerium/js-monorepo/commit/00d5f43ec4bf003b6360f751ec649413de92fc6b))


### Bug Fixes

* add address to issue order counterpart.details ([d950d8c](https://github.com/monerium/js-monorepo/commit/d950d8c750fc32a342c6376cb6c8346c10c22617))
* **openapi:** revert facialSimilarity enum and update changelog ([#194](https://github.com/monerium/js-monorepo/issues/194)) ([03ad1fe](https://github.com/monerium/js-monorepo/commit/03ad1fe2585a1f58ed0f59f095e8db78cdcd15eb))


### Documentation

* pending signatures message field ([a9ccd67](https://github.com/monerium/js-monorepo/commit/a9ccd679c9b83eb822029a62c18087e91465d034))


### Miscellaneous

* added address maximum length to openapi spec ([878d6ce](https://github.com/monerium/js-monorepo/commit/878d6ceded278fc8f18bb2a963ab8163f04c1933))
* document 409 Conflict for POST /profiles ([#195](https://github.com/monerium/js-monorepo/issues/195)) ([669a3f2](https://github.com/monerium/js-monorepo/commit/669a3f2cd547b44cca3709aee677c1db201b4064))
* lock all packages ([66acbdc](https://github.com/monerium/js-monorepo/commit/66acbdc00a53e40fab4f08f63416787807c14d78))

## [2.3.1](https://github.com/monerium/js-monorepo/compare/openapi-v2.3.0...openapi-v2.3.1) (2026-04-29)


### Miscellaneous

* **openapi:** update changelog ([1e7fe74](https://github.com/monerium/js-monorepo/commit/1e7fe74d5c1040618e1d7b3489bf92b08a1f08df))

## [2.3.0](https://github.com/monerium/js-monorepo/compare/openapi-v2.2.0...openapi-v2.3.0) (2026-04-29)


### Features

* **api:** added auth_mode to oauth parameters ([#182](https://github.com/monerium/js-monorepo/issues/182)) ([0202638](https://github.com/monerium/js-monorepo/commit/02026385fc022a4188e961a06a6413c04bc26f65))
* **api:** get countries ([#183](https://github.com/monerium/js-monorepo/issues/183)) ([da9c17d](https://github.com/monerium/js-monorepo/commit/da9c17d00f3d8e515695cf7a89c6f881decbcedc))


### Bug Fixes

* missing profile kind verification item seperation in create profile response ([#180](https://github.com/monerium/js-monorepo/issues/180)) ([35440dc](https://github.com/monerium/js-monorepo/commit/35440dc3e4e9a5e8bb117e0730d994e9afce81a1))
* openapi run lint ([ba86b57](https://github.com/monerium/js-monorepo/commit/ba86b5706ebde323bbe3cb44cd7022a79fd59372))
* **openapi:** lint ([55fbe05](https://github.com/monerium/js-monorepo/commit/55fbe05348f388e36aa2fd29541fca33f7436c41))

## [2.2.0](https://github.com/monerium/js-monorepo/compare/openapi-v2.1.0...openapi-v2.2.0) (2026-04-22)


### Features

* new developer experience docx ([#168](https://github.com/monerium/js-monorepo/issues/168)) ([211888b](https://github.com/monerium/js-monorepo/commit/211888bc26ef8e9870740442d9f4c89783007261))


### Bug Fixes

* openapi link to detail authorization ([b13c099](https://github.com/monerium/js-monorepo/commit/b13c09965e35533d7fac9ec1d1ac0f86e0d7d87d))

## [2.1.0](https://github.com/monerium/js-monorepo/compare/openapi-v2.0.3...openapi-v2.1.0) (2026-04-09)


### Features

* **api:** Orders now include txHashes in the meta field ([b65c40f](https://github.com/monerium/js-monorepo/commit/b65c40f842c65943c05cbc77d5437cc7c44d6a7c))


### Bug Fixes

* links overwritten by b65c40f ([e478344](https://github.com/monerium/js-monorepo/commit/e478344a9105ce7b477aa402abf7bda7380cf402))


### Documentation

* **api:** change profile state from infoRequired to incomplete ([4101d77](https://github.com/monerium/js-monorepo/commit/4101d77fa0032843f6cf7e40c41c57c5fefd90ac))
* **api:** new profile endpoints ([cf83489](https://github.com/monerium/js-monorepo/commit/cf83489c77b2df0cc35559af8ad635851a1509a8))

## [2.0.3](https://github.com/monerium/js-monorepo/compare/openapi-v2.0.2...openapi-v2.0.3) (2026-02-23)


### Bug Fixes

* add trusted published npm and update pipeline ([f9da585](https://github.com/monerium/js-monorepo/commit/f9da5855c47384d3182ee6d15b7f04d29dcf555d))

## [2.0.2](https://github.com/monerium/js-monorepo/compare/openapi-v2.0.1...openapi-v2.0.2) (2026-02-23)


### Bug Fixes

* build ([d1ccdd2](https://github.com/monerium/js-monorepo/commit/d1ccdd2ba7a644b98b38c57eb4a6751d8c037017))
* links ([714c0b2](https://github.com/monerium/js-monorepo/commit/714c0b223789ddd6e8e410090684118dde1b80b5))


### Documentation

* openapi readme ([d0a4197](https://github.com/monerium/js-monorepo/commit/d0a419752bdea41ca4e7a264b2a2a2de4bd31c18))


### Miscellaneous

* lint-staged and editor settings for yaml ([407a721](https://github.com/monerium/js-monorepo/commit/407a721699db2324f287de0a1e9bad5a4bfe2795))
* **openapi:** lint ([5698d2e](https://github.com/monerium/js-monorepo/commit/5698d2ec7b013785a6bbfff7af3d54cc346bcfca))
* **openapi:** styling and lint ([50b7160](https://github.com/monerium/js-monorepo/commit/50b7160d57beae8a92eeebfbe55cbfdfa13f2757))
* pnpm format ([a41e3cd](https://github.com/monerium/js-monorepo/commit/a41e3cd0bbcbf6f825aaedb1b3768210931c8756))

## [2.0.1](https://github.com/monerium/js-monorepo/compare/openapi-v2.0.0...openapi-v2.0.1) (2026-02-20)


### Bug Fixes

* lint ([481b805](https://github.com/monerium/js-monorepo/commit/481b805582cc59642a598af597e3830443e67d84))


### Miscellaneous

* adjust doc base_url, fix links and add publishable openapi ([6316135](https://github.com/monerium/js-monorepo/commit/63161357a18682c4463f3da0e1eb7df6190283da))
