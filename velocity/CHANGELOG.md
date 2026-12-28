# Changelog

## [0.22.0](https://github.com/groundsgg/containers/compare/velocity@v0.21.0...velocity@v0.22.0) (2026-12-28)


### Features

* **catalog:** bake manifest-bearing plugins into proxy and buildserver images ([#302](https://github.com/groundsgg/containers/issues/302)) ([c78506f](https://github.com/groundsgg/containers/commit/c78506f67ccaaef75b3ab68b1d907a1828b482b0))
* **velocity:** bake plugin-agones 3.2.0 ([#313](https://github.com/groundsgg/containers/issues/313)) ([287348e](https://github.com/groundsgg/containers/commit/287348ef05579f0007301424cf1cff520014439d))
* **velocity:** bundle plugin-agones 3.3.0 for round-safe drains ([#316](https://github.com/groundsgg/containers/issues/316)) ([fb3c6bc](https://github.com/groundsgg/containers/commit/fb3c6bccb726d5916608559d1938c1c5e02a1dfc))
* **velocity:** copy managed Floodgate config ([#303](https://github.com/groundsgg/containers/issues/303)) ([6597609](https://github.com/groundsgg/containers/commit/6597609dd0bdd7c3c029d4fe3f0065767aaf6669))
* **velocity:** support Minecraft 26.4 and bundle Agones 3.5.0 ([#362](https://github.com/groundsgg/containers/issues/362)) ([e9fd522](https://github.com/groundsgg/containers/commit/e9fd522e2c5b6d8bb700377aca87424187d491c4))


### Bug Fixes

* **chat:** activate context and level colors in runtimes ([#293](https://github.com/groundsgg/containers/issues/293)) ([34f772b](https://github.com/groundsgg/containers/commit/34f772b0c72efc91a4d875999e9fd21a567cef09))
* **proxy:** protect player proof denial logs in native runtimes ([#308](https://github.com/groundsgg/containers/issues/308)) ([e138f52](https://github.com/groundsgg/containers/commit/e138f529213f9234581c6c168031609956d97d8b))
* **velocity:** bake the bounded transfer drain runtime ([#337](https://github.com/groundsgg/containers/issues/337)) ([f0ef123](https://github.com/groundsgg/containers/commit/f0ef123d01f92d7c5f6b0b8368f22fbc15f69fa0))
* **velocity:** bundle plugin-agones 3.2.1 for handoff-aware drains ([#315](https://github.com/groundsgg/containers/issues/315)) ([5d228d4](https://github.com/groundsgg/containers/commit/5d228d4c2498e5519d9d693abfb7c0f4110b92af))
* **velocity:** verify transfer cookies before the shared IP login limit ([#335](https://github.com/groundsgg/containers/issues/335)) ([80bf475](https://github.com/groundsgg/containers/commit/80bf475ac615c7e97a4820f9ab90743383f6f7a8))

## [0.21.0](https://github.com/groundsgg/containers/compare/velocity@v0.20.1...velocity@v0.21.0) (2026-10-17)


### Features

* **velocity:** bundle plugin-agones 3.0.0 for fullest-first lobbies ([#291](https://github.com/groundsgg/containers/issues/291)) ([eb153c5](https://github.com/groundsgg/containers/commit/eb153c562af306174ca3ae03de1b8d573aeeeb13))

## [0.20.1](https://github.com/groundsgg/containers/compare/velocity@v0.20.0...velocity@v0.20.1) (2026-10-17)


### Bug Fixes

* **chat:** integrate unified messages into proxy and buildserver images ([#288](https://github.com/groundsgg/containers/issues/288)) ([9181244](https://github.com/groundsgg/containers/commit/9181244924c44a9ce338a856ae74cca319c76bbb))

## [0.20.0](https://github.com/groundsgg/containers/compare/velocity@v0.19.0...velocity@v0.20.0) (2026-10-13)


### Features

* **velocity:** bundle plugin-agones 2.2.0 for a paced proxy drain ([#285](https://github.com/groundsgg/containers/issues/285)) ([78a767e](https://github.com/groundsgg/containers/commit/78a767e7903dbb651de2eea5aeb5c598d0b3aee8))

## [0.19.0](https://github.com/groundsgg/containers/compare/velocity@v0.18.0...velocity@v0.19.0) (2026-10-12)


### Features

* **velocity:** bundle plugin-agones 2.1.0 for lobby drain ([#275](https://github.com/groundsgg/containers/issues/275)) ([1f071da](https://github.com/groundsgg/containers/commit/1f071daa718b8e1ddb13616abd981ef0ad3fbe4f))

## [0.18.0](https://github.com/groundsgg/containers/compare/velocity@v0.17.0...velocity@v0.18.0) (2026-10-05)


### Features

* **velocity:** move to velocity 4.2.0 for minecraft 26.3 ([#267](https://github.com/groundsgg/containers/issues/267)) ([4079a7d](https://github.com/groundsgg/containers/commit/4079a7d7233ab19633f022b4876795f847bcf740))

## [0.17.0](https://github.com/groundsgg/containers/compare/velocity@v0.16.1...velocity@v0.17.0) (2026-08-13)


### Features

* **geyser:** bedrock entry point and floodgate delivery ([#223](https://github.com/groundsgg/containers/issues/223)) ([1de7739](https://github.com/groundsgg/containers/commit/1de77390339f177edf20eb698a789911a39df022))

## [0.16.1](https://github.com/groundsgg/containers/compare/velocity@v0.16.0...velocity@v0.16.1) (2026-08-04)


### Bug Fixes

* pin grounds platform plugin 0.6.1 ([#216](https://github.com/groundsgg/containers/issues/216)) ([bd9cb91](https://github.com/groundsgg/containers/commit/bd9cb91dfbfd32083eb4414770a6e9d499dc6443))

## [0.16.0](https://github.com/groundsgg/containers/compare/velocity@v0.15.0...velocity@v0.16.0) (2026-08-04)


### Features

* **velocity:** add opt-in VELOCITY_LOGIN_RATELIMIT for load testing ([#214](https://github.com/groundsgg/containers/issues/214)) ([924bc09](https://github.com/groundsgg/containers/commit/924bc09bc6316435073802560a556ef0d899e17e))

## [0.15.0](https://github.com/groundsgg/containers/compare/velocity@v0.14.2...velocity@v0.15.0) (2026-08-02)


### Features

* **velocity:** add opt-in VELOCITY_ONLINE_MODE=false for load testing ([#210](https://github.com/groundsgg/containers/issues/210)) ([7c05ea4](https://github.com/groundsgg/containers/commit/7c05ea415600c57146728d60d2b928e3f5fe162b))

## [0.14.2](https://github.com/groundsgg/containers/compare/velocity@v0.14.1...velocity@v0.14.2) (2026-08-02)


### Bug Fixes

* **velocity:** stop baking plugin-permissions into the image ([#208](https://github.com/groundsgg/containers/issues/208)) ([d77147f](https://github.com/groundsgg/containers/commit/d77147f062cc23f0d4f6410e12ea47d2813b6ea5))

## [0.14.1](https://github.com/groundsgg/containers/compare/velocity@v0.14.0...velocity@v0.14.1) (2026-08-02)


### Bug Fixes

* **velocity:** bake plugin-agones 0.8.1 — no transfers out of running rounds ([#206](https://github.com/groundsgg/containers/issues/206)) ([511faa5](https://github.com/groundsgg/containers/commit/511faa559c407feb1797b9dc0636325ac4e2b947))

## [0.14.0](https://github.com/groundsgg/containers/compare/velocity@v0.13.0...velocity@v0.14.0) (2026-08-02)


### Features

* **velocity:** bake plugin-agones 0.8.0 ([#204](https://github.com/groundsgg/containers/issues/204)) ([3ea2552](https://github.com/groundsgg/containers/commit/3ea25523155bec891f6e9c7cad19c1e02f1270fe))

## [0.13.0](https://github.com/groundsgg/containers/compare/velocity@v0.12.3...velocity@v0.13.0) (2026-07-27)


### Features

* **velocity:** bundle permissions REST client ([#198](https://github.com/groundsgg/containers/issues/198)) ([74bf138](https://github.com/groundsgg/containers/commit/74bf1380cc8a94d8b57969e1bda105494c51eb78))

## [0.12.3](https://github.com/groundsgg/containers/compare/velocity@v0.12.2...velocity@v0.12.3) (2026-07-25)


### Bug Fixes

* **velocity:** bake plugin-agones 0.7.2 so /agones counts the network ([#195](https://github.com/groundsgg/containers/issues/195)) ([4107794](https://github.com/groundsgg/containers/commit/4107794e968ccab57b9e18d298cf9f0fc4758ff8))
* **velocity:** secure build secret and update permissions plugin ([#197](https://github.com/groundsgg/containers/issues/197)) ([b495464](https://github.com/groundsgg/containers/commit/b495464d4376064647ab82af58edd08e806e00f7))

## [0.12.2](https://github.com/groundsgg/containers/compare/velocity@v0.12.1...velocity@v0.12.2) (2026-07-14)


### Bug Fixes

* **velocity:** bump plugin-permissions to 0.5.0 so permission checks work ([#186](https://github.com/groundsgg/containers/issues/186)) ([b84a0f9](https://github.com/groundsgg/containers/commit/b84a0f940f57515ee8aeab5be7deed3755c572c9))

## [0.12.1](https://github.com/groundsgg/containers/compare/velocity@v0.12.0...velocity@v0.12.1) (2026-07-13)


### Bug Fixes

* **velocity:** plugin-agones 0.7.1 — the proxy can find a pushed gamemode ([#184](https://github.com/groundsgg/containers/issues/184)) ([d293a1f](https://github.com/groundsgg/containers/commit/d293a1fd6012f52fe92bfe3948c232c9a699e201))

## [0.12.0](https://github.com/groundsgg/containers/compare/velocity@v0.11.0...velocity@v0.12.0) (2026-07-13)


### Features

* **velocity:** bake plugin-permissions into the proxy image ([#182](https://github.com/groundsgg/containers/issues/182)) ([d21d688](https://github.com/groundsgg/containers/commit/d21d688925f86400ee9a29734b3cb531c68dd095))

## [0.11.0](https://github.com/groundsgg/containers/compare/velocity@v0.10.0...velocity@v0.11.0) (2026-07-12)


### Features

* **velocity:** platform plugin 0.6.0 (server icon) ([#179](https://github.com/groundsgg/containers/issues/179)) ([541ea18](https://github.com/groundsgg/containers/commit/541ea18589358ed1d5e55acd5b026f1334950d0b))


### Bug Fixes

* **velocity:** upgrade the proxy to 3.5.1 for Minecraft 26.2 ([#181](https://github.com/groundsgg/containers/issues/181)) ([da311f0](https://github.com/groundsgg/containers/commit/da311f08c7f1ab13b067dfe20737d81d2fbafccb))

## [0.10.0](https://github.com/groundsgg/containers/compare/velocity@v0.9.2...velocity@v0.10.0) (2026-06-05)


### Features

* **velocity:** bake grounds-platform velocity plugin (whitelist + MOTD) ([#155](https://github.com/groundsgg/containers/issues/155)) ([4fb0a49](https://github.com/groundsgg/containers/commit/4fb0a49bc095568396975fa52835415a3c634c5b))


### Bug Fixes

* update platform plugin to 0.5.0 ([#160](https://github.com/groundsgg/containers/issues/160)) ([3defd01](https://github.com/groundsgg/containers/commit/3defd01e5edcee58b7b6cf766109b47808dc5053))
* **velocity:** bump grounds-platform plugin to 0.4.1 ([#158](https://github.com/groundsgg/containers/issues/158)) ([c4a25fd](https://github.com/groundsgg/containers/commit/c4a25fdc6507a9bd88cac8bde0e5bd9707f8777f))
* **velocity:** bump plugin-agones-velocity to 0.5.1 ([#157](https://github.com/groundsgg/containers/issues/157)) ([5657d37](https://github.com/groundsgg/containers/commit/5657d374ad8349ba3dfd4ca9f7ad5f7c90c8c079))

## [0.9.2](https://github.com/groundsgg/containers/compare/velocity@v0.9.1...velocity@v0.9.2) (2026-06-04)


### Bug Fixes

* **velocity:** bump Velocity to 3.5.0-SNAPSHOT (601) for MC 26.1.2 support ([#153](https://github.com/groundsgg/containers/issues/153)) ([322ff06](https://github.com/groundsgg/containers/commit/322ff06472e44306c41e5754641eabed0bcb89c5))

## [0.9.1](https://github.com/groundsgg/containers/compare/velocity@v0.9.0...velocity@v0.9.1) (2026-06-04)


### Bug Fixes

* **velocity:** materialize forwarding secret file at boot ([#147](https://github.com/groundsgg/containers/issues/147)) ([207798d](https://github.com/groundsgg/containers/commit/207798dcdec119d0abd9da8453689b438b2dd31d))

## [0.9.0](https://github.com/groundsgg/containers/compare/velocity@v0.8.0...velocity@v0.9.0) (2026-05-19)


### Features

* install grounds runtime from platform packages ([#133](https://github.com/groundsgg/containers/issues/133)) ([0117ee9](https://github.com/groundsgg/containers/commit/0117ee906b61422ccada1e64d98d7c52915df0a7))

## [0.8.0](https://github.com/groundsgg/containers/compare/velocity@v0.7.0...velocity@v0.8.0) (2026-05-12)


### Features

* update agones plugin ([#130](https://github.com/groundsgg/containers/issues/130)) ([6af7e4e](https://github.com/groundsgg/containers/commit/6af7e4ef0253e72bb189e061fc17a1fd69fd04b8))

## [0.7.0](https://github.com/groundsgg/containers/compare/velocity@v0.6.0...velocity@v0.7.0) (2026-05-12)


### Features

* **paper:** release without bundled plugin-agones-paper ([41b6d66](https://github.com/groundsgg/containers/commit/41b6d66e14f837b11486a709c93f5d8126327de6))

## [0.6.0](https://github.com/groundsgg/containers/compare/velocity@v0.5.0...velocity@v0.6.0) (2026-01-04)


### Features

* enable accepts-transfers in velocity ([#41](https://github.com/groundsgg/containers/issues/41)) ([5449da1](https://github.com/groundsgg/containers/commit/5449da14dbff77ea1669f224d45d405cc9595828))

## [0.5.0](https://github.com/groundsgg/containers/compare/velocity@v0.4.0...velocity@v0.5.0) (2026-01-04)


### Features

* switch plugin-server-discovery to plugin-agones in paper and velocity ([1d8d806](https://github.com/groundsgg/containers/commit/1d8d80647b212a82183ca742eb338e100b00394a))

## [0.4.0](https://github.com/groundsgg/containers/compare/velocity@v0.3.0...velocity@v0.4.0) (2026-01-02)


### Features

* add dynamic plugin installation ([#34](https://github.com/groundsgg/containers/issues/34)) ([299b704](https://github.com/groundsgg/containers/commit/299b704e6aacdb5df7eec9a017036017a6b8a9aa))

## [0.3.0](https://github.com/groundsgg/containers/compare/velocity@v0.2.2...velocity@v0.3.0) (2025-12-25)


### Features

* remove forwarding.secret.example and update README for environment variable usage ([e720f81](https://github.com/groundsgg/containers/commit/e720f81fcf39964dbdce86100156f1e4537ce763))


### Bug Fixes

* document the changed values in velocity.toml and revert other changes ([9b81126](https://github.com/groundsgg/containers/commit/9b811269d924645ea9894d990bdf2a0bd7b31b8c))

## [0.2.2](https://github.com/groundsgg/containers/compare/velocity@0.2.1...velocity@v0.2.2) (2025-12-24)


### Bug Fixes

* **velocity:** align startup flags with docs ([#26](https://github.com/groundsgg/containers/issues/26)) ([f449b67](https://github.com/groundsgg/containers/commit/f449b67bdda24b4bdf1bacbaf36c53c4af97c68c))

## [0.2.1](https://github.com/groundsgg/containers/compare/velocity@v0.2.0...velocity@0.2.1) (2025-12-24)


### Bug Fixes

* **velocity:** optimize docker image ([#23](https://github.com/groundsgg/containers/issues/23)) ([5815c1a](https://github.com/groundsgg/containers/commit/5815c1aeded3536183fc12eacf28492a5c58f549))

## [0.2.0](https://github.com/groundsgg/containers/compare/velocity@v0.1.0...velocity@v0.2.0) (2025-12-24)


### Features

* add labels to the velocity Dockerfile ([#18](https://github.com/groundsgg/containers/issues/18)) ([118db60](https://github.com/groundsgg/containers/commit/118db6078ae5ff82025ce0d021b9e473099bb6ce))

## [0.1.0](https://github.com/groundsgg/containers/compare/velocity@v0.0.1...velocity@v0.1.0) (2025-12-23)


### Features

* add velocity image ([#13](https://github.com/groundsgg/containers/issues/13)) ([1caed07](https://github.com/groundsgg/containers/commit/1caed07e382ad8abc1845d7e8e9ebad02742ef48))
