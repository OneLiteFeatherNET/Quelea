# Changelog

## [0.5.1](https://github.com/OneLiteFeatherNET/Quelea/compare/v0.5.0...v0.5.1) (2026-12-20)


### Bug Fixes

* **deps:** update dependency com.velocitypowered:velocity-api to v4.4.0 ([#55](https://github.com/OneLiteFeatherNET/Quelea/issues/55)) ([15b94a5](https://github.com/OneLiteFeatherNET/Quelea/commit/15b94a562d15aa9faccdcd17cbbb6494d475ba7a))
* **deps:** update dependency com.velocitypowered:velocity-api to v4.4.1 ([#59](https://github.com/OneLiteFeatherNET/Quelea/issues/59)) ([aa2d7a7](https://github.com/OneLiteFeatherNET/Quelea/commit/aa2d7a72589a84255b0d6d0dd875d211f89eee60))
* **deps:** update dependency io.sentry:sentry-bom to v8.63.0 ([#32](https://github.com/OneLiteFeatherNET/Quelea/issues/32)) ([c684e89](https://github.com/OneLiteFeatherNET/Quelea/commit/c684e89facb89d010680e09917851b469e03a3ac))
* **deps:** update dependency io.sentry:sentry-bom to v8.64.0 ([#37](https://github.com/OneLiteFeatherNET/Quelea/issues/37)) ([614b1ab](https://github.com/OneLiteFeatherNET/Quelea/commit/614b1abdec1d42abf03802abc8e8e4c9270039bf))
* **deps:** update dependency io.sentry:sentry-bom to v8.65.0 ([#42](https://github.com/OneLiteFeatherNET/Quelea/issues/42)) ([1d73580](https://github.com/OneLiteFeatherNET/Quelea/commit/1d73580b067d143b94d02cae40951d8670f84859))
* **deps:** update dependency io.sentry:sentry-bom to v8.65.1 ([#58](https://github.com/OneLiteFeatherNET/Quelea/issues/58)) ([0243540](https://github.com/OneLiteFeatherNET/Quelea/commit/02435403d00e7d93ccdf45036c581d74ff3d93e8))

## [0.5.0](https://github.com/OneLiteFeatherNET/Quelea/compare/v0.4.0...v0.5.0) (2026-10-30)


### Features

* **party:** let players ask to join and open parties to everyone ([#29](https://github.com/OneLiteFeatherNET/Quelea/issues/29)) ([7bde4c3](https://github.com/OneLiteFeatherNET/Quelea/commit/7bde4c3abc55d976d04b23a71459c2131a37dedb))


### Bug Fixes

* **party:** keep a party alive after its other members leave ([#27](https://github.com/OneLiteFeatherNET/Quelea/issues/27)) ([9e8ae8f](https://github.com/OneLiteFeatherNET/Quelea/commit/9e8ae8f29b2635733c8b56265a69ed03978548ee))

## [0.4.0](https://github.com/OneLiteFeatherNET/Quelea/compare/v0.3.0...v0.4.0) (2026-10-30)


### Features

* **observability:** report errors to sentry ([#23](https://github.com/OneLiteFeatherNET/Quelea/issues/23)) ([272d138](https://github.com/OneLiteFeatherNET/Quelea/commit/272d138f23b9c2628f78e06781ba9896fea23466))

## [0.3.0](https://github.com/OneLiteFeatherNET/Quelea/compare/v0.2.0...v0.3.0) (2026-10-28)


### Features

* **party:** bring the party back to the lobby with its leader ([#21](https://github.com/OneLiteFeatherNET/Quelea/issues/21)) ([38d35c4](https://github.com/OneLiteFeatherNET/Quelea/commit/38d35c4438eea056f4da3f65b5ab25b549a585f5))
* **velocity:** give party messages colour, clickable help and open translations ([#18](https://github.com/OneLiteFeatherNET/Quelea/issues/18)) ([f3c89e2](https://github.com/OneLiteFeatherNET/Quelea/commit/f3c89e215945b16fcde7c2ed4c24814c9bc25e93))

## [0.2.0](https://github.com/OneLiteFeatherNET/Quelea/compare/v0.1.0...v0.2.0) (2026-10-28)


### Features

* **api:** authenticate clients with entra id and make writes safe to retry ([#11](https://github.com/OneLiteFeatherNET/Quelea/issues/11)) ([b429354](https://github.com/OneLiteFeatherNET/Quelea/commit/b4293545b0ddc6bbce8e5abf63e513349d335915))
* **observability:** push metrics over otlp ([#7](https://github.com/OneLiteFeatherNET/Quelea/issues/7)) ([71d8b0e](https://github.com/OneLiteFeatherNET/Quelea/commit/71d8b0e8e89e8e6cfde045193c034c9390b8e1f2))
* **observability:** record party statistics ([#13](https://github.com/OneLiteFeatherNET/Quelea/issues/13)) ([8a18392](https://github.com/OneLiteFeatherNET/Quelea/commit/8a183925cf20fc2473290c3cdf1903d9505509e7))
* **party:** close lonely parties and protect event streams ([#8](https://github.com/OneLiteFeatherNET/Quelea/issues/8)) ([905e129](https://github.com/OneLiteFeatherNET/Quelea/commit/905e1296212c82d4a61451deef456ffd0cb64374))


### Bug Fixes

* **observability:** tag exported metrics with the pod name ([#9](https://github.com/OneLiteFeatherNET/Quelea/issues/9)) ([86ea03a](https://github.com/OneLiteFeatherNET/Quelea/commit/86ea03ad8ca60e9de60ba3dd22991e30239312d6))

## 0.1.0 (2026-10-28)


### Features

* **party:** add distributed party service and velocity plugin ([#4](https://github.com/OneLiteFeatherNET/Quelea/issues/4)) ([182c159](https://github.com/OneLiteFeatherNET/Quelea/commit/182c159d25a515f9af48b660e19aecefe9703e8b))


### Documentation

* **openspec:** propose add-party-service ([#1](https://github.com/OneLiteFeatherNET/Quelea/issues/1)) ([3258e3d](https://github.com/OneLiteFeatherNET/Quelea/commit/3258e3dbe80932e49af393f6a85f5998c331761d))
