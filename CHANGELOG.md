# Changelog

## [0.2.1](https://github.com/mage-space/mage-typescript/compare/v0.2.0...v0.2.1) (2026-12-08)


### Features

* sync API spec ([#17](https://github.com/mage-space/mage-typescript/issues/17)) ([b99bf95](https://github.com/mage-space/mage-typescript/commit/b99bf953147483dd3f939e112663ce03dca06bf4))

## [0.2.0](https://github.com/mage-space/mage-typescript/compare/v0.1.0...v0.2.0) (2026-12-04)


### ⚠ BREAKING CHANGES

* Berry, Blueberry, Kiwi and Raspberry no longer have typed configs: Mage has deprecated them. Use Lemon for video. ([#14](https://github.com/mage-space/mage-typescript/issues/14))

### Features

* Photoshoot (`photoshoot`): a whole set of photos of one person, pet or product from one photo, in four tiers: `photoshoot`, `photoshoot-ultra`, `photoshoot-plus` and `photoshoot-lite`. ([#14](https://github.com/mage-space/mage-typescript/issues/14)) ([1eacc2e](https://github.com/mage-space/mage-typescript/commit/1eacc2e7a323e7fc4b3b4256a02678ffd778a958))
* Every request carries `results`: every output in order, one for most models and every photo of a photoshoot, the cover first. Each output has an `id`. ([#14](https://github.com/mage-space/mage-typescript/issues/14))
* A new error code, `input_unusable`: the request could not use one of its own files (gone, unreadable, or a length or shape the model refuses), and it is refunded. ([#14](https://github.com/mage-space/mage-typescript/issues/14))

## [0.1.0](https://github.com/mage-space/mage-typescript/compare/v0.0.1...v0.1.0) (2026-12-01)


### ⚠ BREAKING CHANGES

* grok_image no longer takes the `grok-imagine-image-quality` model_id (the default is now `grok-imagine-image-2.0`), and blueberry no longer takes `audio`.

### Features

* sync API spec ([#11](https://github.com/mage-space/mage-typescript/issues/11)) ([8e1ba75](https://github.com/mage-space/mage-typescript/commit/8e1ba75b46d39600338132dcdccbc144ec0bd012))
* sync API spec ([#13](https://github.com/mage-space/mage-typescript/issues/13)) ([2e4561c](https://github.com/mage-space/mage-typescript/commit/2e4561c3e391b762b4182b1ce47ab353d198e4a2))

## [0.0.1](https://github.com/mage-space/mage-typescript/compare/v0.0.0...v0.0.1) (2026-10-29)


### Features

* provider block reason and stage on MageGenerationError ([#10](https://github.com/mage-space/mage-typescript/issues/10)) ([a1621f9](https://github.com/mage-space/mage-typescript/commit/a1621f948b28f5fd6e27054233b84b098374883e))
* sync API spec ([#3](https://github.com/mage-space/mage-typescript/issues/3)) ([a267f4e](https://github.com/mage-space/mage-typescript/commit/a267f4eea69f3effa700b46afc7227499866089b))
* sync API spec ([#5](https://github.com/mage-space/mage-typescript/issues/5)) ([de0af35](https://github.com/mage-space/mage-typescript/commit/de0af3590d2e2a6c1ee6203fe6232e82cf995c3e))
* sync API spec ([#8](https://github.com/mage-space/mage-typescript/issues/8)) ([9ff7668](https://github.com/mage-space/mage-typescript/commit/9ff766844dfeba9bd047c90df1966162fda55009))
