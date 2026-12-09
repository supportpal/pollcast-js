## [3.1.3](https://github.com/supportpal/pollcast-js/compare/v3.1.2...v3.1.3) (2026-12-09)

### Bug Fixes

* **deps:** bump ws from 8.22.0 to 8.23.1 ([#684](https://github.com/supportpal/pollcast-js/issues/684)) ([c789439](https://github.com/supportpal/pollcast-js/commit/c7894396c10bdd9842bcd485c262df450b7e8494))

## [3.1.2](https://github.com/supportpal/pollcast-js/compare/v3.1.1...v3.1.2) (2026-12-09)

### Bug Fixes

* **deps:** bump socket.io-parser from 4.2.4 to 4.2.7 ([#683](https://github.com/supportpal/pollcast-js/issues/683)) ([1b1b634](https://github.com/supportpal/pollcast-js/commit/1b1b63472a9234a38b5afe752e954cbcecbd80f5))

## [3.1.1](https://github.com/supportpal/pollcast-js/compare/v3.1.0...v3.1.1) (2026-10-13)

### Bug Fixes

* keep a channel joined again before its unsubscribe completes ([#661](https://github.com/supportpal/pollcast-js/issues/661)) ([a9faf94](https://github.com/supportpal/pollcast-js/commit/a9faf94722e70b31048beef517933e302af3c14c))

## [3.1.0](https://github.com/supportpal/pollcast-js/compare/v3.0.1...v3.1.0) (2026-02-23)

### Features

* perform reconnection on token expiration on all relevant routes ([#632](https://github.com/supportpal/pollcast-js/issues/632)) ([062f3c9](https://github.com/supportpal/pollcast-js/commit/062f3c9accbd498bbe557f6f3479c656e72454bd))

## [3.0.1](https://github.com/supportpal/pollcast-js/compare/v3.0.0...v3.0.1) (2026-02-17)

### Bug Fixes

* don't trigger failCallback on network errors ([329ae56](https://github.com/supportpal/pollcast-js/commit/329ae561c2b743197689ad78c2faf587eaa4b2ff))

## [3.0.0](https://github.com/supportpal/pollcast-js/compare/v2.2.4...v3.0.0) (2026-02-17)

### ⚠ BREAKING CHANGES

* replace XMLHttpRequest with fetch API (#630)

### Features

* replace XMLHttpRequest with fetch API ([#630](https://github.com/supportpal/pollcast-js/issues/630)) ([e82e729](https://github.com/supportpal/pollcast-js/commit/e82e7290865aa75067372688ed3f871f503e5b36))

## [2.2.4](https://github.com/supportpal/pollcast-js/compare/v2.2.3...v2.2.4) (2026-02-16)


### Bug Fixes

* **deps:** bump js-yaml ([#629](https://github.com/supportpal/pollcast-js/issues/629)) ([3a32988](https://github.com/supportpal/pollcast-js/commit/3a32988f3f3dd22128239c86d33813923a58a845))

## [2.2.3](https://github.com/supportpal/pollcast-js/compare/v2.2.2...v2.2.3) (2026-02-13)


### Bug Fixes

* force release ([e14911a](https://github.com/supportpal/pollcast-js/commit/e14911ab7313bd313172f679f29d9761f1db8414))

## [2.2.2](https://github.com/supportpal/pollcast-js/compare/v2.2.1...v2.2.2) (2026-02-13)


### Bug Fixes

* use semantic release v25 ([7d810a1](https://github.com/supportpal/pollcast-js/commit/7d810a1618d4d8191537d4158bda0e8cda03c3b7))

## [2.2.1](https://github.com/supportpal/pollcast-js/compare/v2.2.0...v2.2.1) (2026-02-13)


### Bug Fixes

* response data on expired token ([#621](https://github.com/supportpal/pollcast-js/issues/621)) ([6535bbf](https://github.com/supportpal/pollcast-js/commit/6535bbf6c3d5f521fde68d0939c07a366e74ed06))

# [2.2.0](https://github.com/supportpal/pollcast-js/compare/v2.1.0...v2.2.0) (2026-02-13)


### Features

* reconnect on expired token ([#619](https://github.com/supportpal/pollcast-js/issues/619)) ([53a1ea0](https://github.com/supportpal/pollcast-js/commit/53a1ea08c804faea4ef0b1b49d425e50a231f4f6))

# [2.1.0](https://github.com/supportpal/pollcast-js/compare/v2.0.0...v2.1.0) (2025-07-18)


### Features

* add x-socket-id header ([#580](https://github.com/supportpal/pollcast-js/issues/580)) ([b521753](https://github.com/supportpal/pollcast-js/commit/b52175313aae85ee1c353b952fd2b9a74fa68733))

# [2.0.0](https://github.com/supportpal/pollcast-js/compare/v1.4.6...v2.0.0) (2025-06-20)


### chore

* add laravel-echo to peer dependencies ([45b51b1](https://github.com/supportpal/pollcast-js/commit/45b51b17ee09aca71fd0e237f6f60d9029e4f62c))


### BREAKING CHANGES

* laravel-echo@2 must now be installed separately alongside this package

## [1.4.6](https://github.com/supportpal/pollcast-js/compare/v1.4.5...v1.4.6) (2025-05-29)


### Bug Fixes

* **deps:** bump laravel-echo from 1.17.1 to 2.0.2 ([#575](https://github.com/supportpal/pollcast-js/issues/575)) ([da56df2](https://github.com/supportpal/pollcast-js/commit/da56df2a5c89a1bbab034cab4a636d3b1118eebe))

## [1.4.5](https://github.com/supportpal/pollcast-js/compare/v1.4.4...v1.4.5) (2025-05-29)


### Bug Fixes

* subscribe sometimes runs before successful connection ([#581](https://github.com/supportpal/pollcast-js/issues/581)) ([49b229e](https://github.com/supportpal/pollcast-js/commit/49b229ed75560dc619c5e9405e0aa715c8df7962))

## [1.4.4](https://github.com/supportpal/pollcast-js/compare/v1.4.3...v1.4.4) (2024-11-26)


### Bug Fixes

* **deps:** bump laravel-echo from 1.15.3 to 1.17.1 ([#522](https://github.com/supportpal/pollcast-js/issues/522)) ([5088ba0](https://github.com/supportpal/pollcast-js/commit/5088ba0405073aef251c70701543a0d628ed4b29))

## [1.4.3](https://github.com/supportpal/pollcast-js/compare/v1.4.2...v1.4.3) (2024-11-21)


### Bug Fixes

* remove universal time ([#503](https://github.com/supportpal/pollcast-js/issues/503)) ([ec3f19f](https://github.com/supportpal/pollcast-js/commit/ec3f19f9e8e334c811ff0a69ae0a069d85e4ed6b))

## [1.4.2](https://github.com/supportpal/pollcast-js/compare/v1.4.1...v1.4.2) (2024-11-20)


### Bug Fixes

* **deps:** bump axios and bundlewatch ([#510](https://github.com/supportpal/pollcast-js/issues/510)) ([a01fb3e](https://github.com/supportpal/pollcast-js/commit/a01fb3ed99a2284d1546ee2bfb9bf9a12a7ee653))

## [1.4.1](https://github.com/supportpal/pollcast-js/compare/v1.4.0...v1.4.1) (2023-12-07)


### Bug Fixes

* allow cross-site requests with credentials ([#410](https://github.com/supportpal/pollcast-js/issues/410)) ([642c53e](https://github.com/supportpal/pollcast-js/commit/642c53e986e0bd33c6c0dbbe98d1f39ec62abf1d))

# [1.4.0](https://github.com/supportpal/pollcast-js/compare/v1.3.3...v1.4.0) (2023-12-04)


### Features

* add typescript declaration files ([#411](https://github.com/supportpal/pollcast-js/issues/411)) ([80a6998](https://github.com/supportpal/pollcast-js/commit/80a69987be0d784d090cbf7479a9c79e58d3a8d5))

## [1.3.3](https://github.com/supportpal/pollcast-js/compare/v1.3.2...v1.3.3) (2023-11-30)


### Bug Fixes

* package exports ([#403](https://github.com/supportpal/pollcast-js/issues/403)) ([5f11e19](https://github.com/supportpal/pollcast-js/commit/5f11e19836aa024f6129c3b46abb35b870c22882))

## [1.3.2](https://github.com/supportpal/pollcast-js/compare/v1.3.1...v1.3.2) (2023-08-15)


### Bug Fixes

* use sendBeacon when unsubscribing from channel ([#343](https://github.com/supportpal/pollcast-js/issues/343)) ([3a47a92](https://github.com/supportpal/pollcast-js/commit/3a47a92e76a30a2f3fd9a9463d8ca88547bd1dc9))

## [1.3.1](https://github.com/supportpal/pollcast-js/compare/v1.3.0...v1.3.1) (2023-04-06)


### Bug Fixes

* **deps:** bump laravel-echo from 1.11.5 to 1.15.0 ([#333](https://github.com/supportpal/pollcast-js/issues/333)) ([f6a41f9](https://github.com/supportpal/pollcast-js/commit/f6a41f938709f209beaea85284a931da67153e13))

# [1.3.0](https://github.com/supportpal/pollcast-js/compare/v1.2.3...v1.3.0) (2023-04-06)


### Features

* add auth header support ([#330](https://github.com/supportpal/pollcast-js/issues/330)) ([951551c](https://github.com/supportpal/pollcast-js/commit/951551c39d842d101c369f74be0a48ec2f1d5def))

## [1.2.3](https://github.com/supportpal/pollcast-js/compare/v1.2.2...v1.2.3) (2022-04-13)


### Bug Fixes

* **deps:** bump laravel-echo from 1.11.4 to 1.11.5 ([#246](https://github.com/supportpal/pollcast-js/issues/246)) ([d457d41](https://github.com/supportpal/pollcast-js/commit/d457d41b0224d2d010bf499d38c9e6d958ff1779))

## [1.2.2](https://github.com/supportpal/pollcast-js/compare/v1.2.1...v1.2.2) (2022-03-18)


### Bug Fixes

* unset socket id after disconnection ([#238](https://github.com/supportpal/pollcast-js/issues/238)) ([ebe7f35](https://github.com/supportpal/pollcast-js/commit/ebe7f3589b8cedfe45d47141f9f3ad0f254acd5f))

## [1.2.1](https://github.com/supportpal/pollcast-js/compare/v1.2.0...v1.2.1) (2022-03-17)


### Bug Fixes

* **deps:** bump laravel-echo from 1.11.3 to 1.11.4 ([#237](https://github.com/supportpal/pollcast-js/issues/237)) ([cb755a9](https://github.com/supportpal/pollcast-js/commit/cb755a962d4d9eb635aca25ec7d97b2511efb1a9))

# [1.2.0](https://github.com/supportpal/pollcast-js/compare/v1.1.4...v1.2.0) (2022-03-16)


### Features

* add global request fail event ([#232](https://github.com/supportpal/pollcast-js/issues/232)) ([19eab08](https://github.com/supportpal/pollcast-js/commit/19eab083974e1bdb5db327c890ee42e6616d2d7b))

## [1.1.4](https://github.com/supportpal/pollcast-js//compare/v1.1.3...v1.1.4) (2022-03-16)


### Bug Fixes

* **deps:** bump follow-redirects from 1.14.7 to 1.14.9 ([#234](https://github.com/supportpal/pollcast-js//issues/234)) ([5c8a3e3](https://github.com/supportpal/pollcast-js//commit/5c8a3e30332fd091d285da67f064a21254601cee))

## [1.1.3](https://github.com/supportpal/pollcast-js//compare/v1.1.2...v1.1.3) (2022-03-16)


### Bug Fixes

* **deps:** bump path-parse from 1.0.6 to 1.0.7 ([#235](https://github.com/supportpal/pollcast-js//issues/235)) ([35a078c](https://github.com/supportpal/pollcast-js//commit/35a078cb85c07cb01151c1bd56e3e174587c9b27))

## [1.1.2](https://github.com/supportpal/pollcast-js//compare/v1.1.1...v1.1.2) (2021-10-26)


### Bug Fixes

* **deps:** bump laravel-echo from 1.11.2 to 1.11.3 ([#136](https://github.com/supportpal/pollcast-js//issues/136)) ([cb907b8](https://github.com/supportpal/pollcast-js//commit/cb907b8ed0b79c4a0ebb6f62dc7dda344039e6e3))

## [1.1.1](https://github.com/supportpal/pollcast-js//compare/v1.1.0...v1.1.1) (2021-08-31)


### Bug Fixes

* **deps:** bump laravel-echo from 1.11.1 to 1.11.2 ([#88](https://github.com/supportpal/pollcast-js//issues/88)) ([b3ba61a](https://github.com/supportpal/pollcast-js//commit/b3ba61a5b16c3bb9b27c92b01fc02969c9fc7b6e))

# [1.1.0](https://github.com/supportpal/pollcast-js//compare/v1.0.3...v1.1.0) (2021-08-19)


### Features

* resubscribe on disconnect ([#78](https://github.com/supportpal/pollcast-js//issues/78)) ([6083b38](https://github.com/supportpal/pollcast-js//commit/6083b383ff49596b565f9ee391a58a42cc81e15e))

## [1.0.3](https://github.com/supportpal/pollcast-js//compare/v1.0.2...v1.0.3) (2021-08-04)


### Bug Fixes

* **deps:** bump laravel-echo from 1.11.0 to 1.11.1 ([#60](https://github.com/supportpal/pollcast-js//issues/60)) ([04b29b8](https://github.com/supportpal/pollcast-js//commit/04b29b8d7f573fd088a52e8a7fbb656c6c5642e7))

## [1.0.2](https://github.com/supportpal/pollcast-js//compare/v1.0.1...v1.0.2) (2021-06-29)


### Bug Fixes

* update npm ignore list ([557ac49](https://github.com/supportpal/pollcast-js//commit/557ac49a987df35e44780f8eb6b0d8f066ffd31a))

## [1.0.1](https://github.com/supportpal/pollcast-js//compare/v1.0.0...v1.0.1) (2021-06-29)


### Bug Fixes

* unable to publish to npm ([d5fabb6](https://github.com/supportpal/pollcast-js//commit/d5fabb66c8782a9243a6ade7edb8a0a593ef0630))

# 1.0.0 (2021-06-29)


### Features

* enable semantic release ([#18](https://github.com/supportpal/pollcast-js//issues/18)) ([0bd31c9](https://github.com/supportpal/pollcast-js//commit/0bd31c913bbd6ddc64543a5f5d1f87f01ac26b14))
