# Changelog

## [0.8.1](https://github.com/Zebradil/sito/compare/v0.8.0...v0.8.1) (2026-12-11)


### Documentation

* clarify sito routing on landing page ([#98](https://github.com/Zebradil/sito/issues/98)) ([73541a6](https://github.com/Zebradil/sito/commit/73541a64d58c11f2023997be32b54fda4983962b))
* clarify sito substituter defaults ([#97](https://github.com/Zebradil/sito/issues/97)) ([bbda0a5](https://github.com/Zebradil/sito/commit/bbda0a5bfaca92deaeaf4296b15332e1eee3a7de))
* show nix run as the default install tab ([#104](https://github.com/Zebradil/sito/issues/104)) ([5ffcc44](https://github.com/Zebradil/sito/commit/5ffcc44bd92b164a2229150d88cf89e1e3109361))

## [0.8.0](https://github.com/Zebradil/sito/compare/v0.7.0...v0.8.0) (2026-11-21)


### Features

* **metrics:** count NAR fallbacks and describe every dashboard panel ([#74](https://github.com/Zebradil/sito/issues/74)) ([6d281e5](https://github.com/Zebradil/sito/commit/6d281e5f6b035abbc2af076408c15d58e4d2d006))


### Fixes

* **proxy:** charge connect and header time to NAR throughput again ([#75](https://github.com/Zebradil/sito/issues/75)) ([fe9db2f](https://github.com/Zebradil/sito/commit/fe9db2f01bbc6f8396994d741ceb6cdf7e64f588))

## [0.7.0](https://github.com/Zebradil/sito/compare/v0.6.1...v0.7.0) (2026-11-21)


### ⚠ BREAKING CHANGES

* **proxy:** narinfos are no longer relayed byte for byte, and NARs reach Nix decompressed. The `affinity_entries` field of /status and the `sito_affinity_entries` metric are removed. Narinfos Nix cached before this release keep their old URLs for up to 30 days; to drop them at once, set `q="DELETE FROM NARs WHERE cache IN (SELECT id FROM BinaryCaches WHERE url = 'http://127.0.0.1:5001')"`, then run `sudo find /root/.cache/nix /var/root/.cache/nix -maxdepth 1 -name 'binary-cache-*.sqlite' -exec sqlite3 {} "$q" \;` and `find ~/.cache/nix -maxdepth 1 -name 'binary-cache-*.sqlite' -exec sqlite3 {} "$q" \;` END_COMMIT_OVERRIDE

### Features

* **proxy:** serve NARs from any upstream holding the same NarHash ([#72](https://github.com/Zebradil/sito/issues/72)) ([4d356f2](https://github.com/Zebradil/sito/commit/4d356f237c6977d25994b923d70c2721ccdfc046))

## [0.6.1](https://github.com/Zebradil/sito/compare/v0.6.0...v0.6.1) (2026-11-20)


### Fixes

* **deps:** update docs-kit to v0.11.1 ([#54](https://github.com/Zebradil/sito/issues/54)) ([f103266](https://github.com/Zebradil/sito/commit/f1032667fe37286eaf20666dad503acf8036e017))
* **deps:** update docs-kit to v0.12.0 ([#65](https://github.com/Zebradil/sito/issues/65)) ([09fa7b3](https://github.com/Zebradil/sito/commit/09fa7b35330b13e6bfd144ca158a88a19c4b1b7c))
* **proxy:** skip down upstreams with full NAR slots instead of queueing ([#69](https://github.com/Zebradil/sito/issues/69)) ([42caef9](https://github.com/Zebradil/sito/commit/42caef9a98979110a166d64a97a74f5f7a842538))


### Documentation

* count docs site visitors with Umami ([#56](https://github.com/Zebradil/sito/issues/56)) ([2703bef](https://github.com/Zebradil/sito/commit/2703befe7fd32b0b7de3a04351c7e07fd0cd57f9))
* install docs-kit from npm ([#58](https://github.com/Zebradil/sito/issues/58)) ([6f2bc45](https://github.com/Zebradil/sito/commit/6f2bc45880da3875762ca58e6ba15a0ee84b3b75))
* publish docs of past releases with docs-kit 0.11.0 ([#60](https://github.com/Zebradil/sito/issues/60)) ([7970a8b](https://github.com/Zebradil/sito/commit/7970a8b5fbbd80cdad640e296caa1b036afa2f24))
* use remote site.yaml schema URL ([#64](https://github.com/Zebradil/sito/issues/64)) ([572457e](https://github.com/Zebradil/sito/commit/572457ef4729b7ac9e73c180429bdbb1cebea804))

## [0.6.0](https://github.com/Zebradil/sito/compare/v0.5.0...v0.6.0) (2026-11-02)


### Features

* per-upstream max-inflight cap on NAR transfers ([#49](https://github.com/Zebradil/sito/issues/49)) ([67b247a](https://github.com/Zebradil/sito/commit/67b247a095848f7f9360b8d590f3a4f12a47d05f))


### Fixes

* use stdenv.hostPlatform.system for default package ([#48](https://github.com/Zebradil/sito/issues/48)) ([245cb26](https://github.com/Zebradil/sito/commit/245cb26aa84d567f25f8492236ebe53ffe3f3fd2))

## [0.5.0](https://github.com/Zebradil/sito/compare/v0.4.0...v0.5.0) (2026-10-18)


### Features

* add X-Sito-Upstream header and ncro comparison page ([#43](https://github.com/Zebradil/sito/issues/43)) ([393a411](https://github.com/Zebradil/sito/commit/393a411d391fd3a98efb117c90bb9178c9e7617e))


### Documentation

* drop todo.md in favour of the ADRs ([#45](https://github.com/Zebradil/sito/issues/45)) ([1df9a1c](https://github.com/Zebradil/sito/commit/1df9a1ce993ca5f370ddefec419f3aa29cfa6ed4))

## [0.4.0](https://github.com/Zebradil/sito/compare/v0.3.0...v0.4.0) (2026-10-09)


### Features

* Grafana dashboard for /metrics ([#37](https://github.com/Zebradil/sito/issues/37)) ([e90ff8c](https://github.com/Zebradil/sito/commit/e90ff8c0617484145295b10143b78f8d8d33660f)), closes [#33](https://github.com/Zebradil/sito/issues/33)


### Fixes

* **deps:** update docs-kit to v0.5.0 ([#36](https://github.com/Zebradil/sito/issues/36)) ([eb4139f](https://github.com/Zebradil/sito/commit/eb4139ff507d67bf3738307d31a4abd76d9e0da0))
* exit on accept failure instead of hanging ([#35](https://github.com/Zebradil/sito/issues/35)) ([bf0a60a](https://github.com/Zebradil/sito/commit/bf0a60a1d55e1adac8d8553f43d5eef88c064e5e))


### Documentation

* dedicated monitoring guide ([#32](https://github.com/Zebradil/sito/issues/32)) ([e46bdbf](https://github.com/Zebradil/sito/commit/e46bdbf9a74caf647373056a630e973a0166f8e7))
* **monitoring:** explain vmagent status checks ([ad1f8f7](https://github.com/Zebradil/sito/commit/ad1f8f7379891818d56eb8426c7b725d70a8af6f))

## [0.3.0](https://github.com/Zebradil/sito/compare/v0.2.1...v0.3.0) (2026-10-05)


### Features

* Prometheus /metrics, histograms and darwin vmagent shipping ([#30](https://github.com/Zebradil/sito/issues/30)) ([11ec93e](https://github.com/Zebradil/sito/commit/11ec93ecb4c21049a32843ea209008fe1a923ea0))

## [0.2.1](https://github.com/Zebradil/sito/compare/v0.2.0...v0.2.1) (2026-10-05)


### Documentation

* add ncro-related todos ([f24f991](https://github.com/Zebradil/sito/commit/f24f9916cc92b21a8c47b236cabb48e3dcf94309))
* bootstrap docs-kit site ([#26](https://github.com/Zebradil/sito/issues/26)) ([80850a7](https://github.com/Zebradil/sito/commit/80850a7f1e6df7b8f90aad8ef138d6a5ece08215))
* sieve theme, funnel logo and request cascade on the landing page ([#29](https://github.com/Zebradil/sito/issues/29)) ([591985e](https://github.com/Zebradil/sito/commit/591985ecaacbc2c6e943bc98c03dddb7bed72042))
* write the docs site pages and retire docs/*.md ([#28](https://github.com/Zebradil/sito/issues/28)) ([6e99ddd](https://github.com/Zebradil/sito/commit/6e99ddde267d88e462c7a629dff680a4924321f7))

## [0.2.0](https://github.com/Zebradil/sito/compare/v0.1.0...v0.2.0) (2026-10-02)


### Features

* add nixosModule and darwinModule ([0df777c](https://github.com/Zebradil/sito/commit/0df777cedfa830e030332ba24140f16c6edb976d))
* implement proxy core v1 ([23e3a16](https://github.com/Zebradil/sito/commit/23e3a16c83d99d43b702fc2e00e68199ed0c2486))
* **module:** named tiers that merge across modules ([#21](https://github.com/Zebradil/sito/issues/21)) ([7b02eff](https://github.com/Zebradil/sito/commit/7b02effec25c52451476cb3f53d63e7f79488b3d))
* read the cache push URL from a variable ([#9](https://github.com/Zebradil/sito/issues/9)) ([519d898](https://github.com/Zebradil/sito/commit/519d8988f233b1e2c805fa734145ca01986be5ef))


### Fixes

* address findings from the documentation pass ([4e646a3](https://github.com/Zebradil/sito/commit/4e646a341da04685aff3d1be3076d94ec28aab5e))
* **darwin:** coerce configFile to string in ProgramArguments ([0d1f479](https://github.com/Zebradil/sito/commit/0d1f4790fe3e5ebe7bbb4abaa372e1167aaaa348))
* **darwin:** write daemon logs to /var/log/sito.log ([a3ff1fc](https://github.com/Zebradil/sito/commit/a3ff1fc2c50adc528c7294108df80268791b74da))
* **deps:** update rust crate toml to v1 ([#2](https://github.com/Zebradil/sito/issues/2)) ([130d04a](https://github.com/Zebradil/sito/commit/130d04ac9a670575f676880847ef4c1f4545da6f))
* make launchd daemon wait for /nix/store to get mounted ([5476642](https://github.com/Zebradil/sito/commit/5476642d29d1a696ad4b4b3eb63c043adb258e45))
* **proxy:** bound idle NAR upstream reads at 60s ([a7098f2](https://github.com/Zebradil/sito/commit/a7098f282776a81308f4cc2a7d5ee5995967bc1a))
* **proxy:** keep NAR slots off the accept loop and expose usage ([ac0b75d](https://github.com/Zebradil/sito/commit/ac0b75df33b0974c2261a6ce4b47be399e09ea1c))
* **proxy:** surface NAR body failures fast and count them ([d53e3aa](https://github.com/Zebradil/sito/commit/d53e3aa1ad8a64629cae853b9c678247b2ef0f87))
* **select:** try the affinity upstream even when marked down ([1a1111a](https://github.com/Zebradil/sito/commit/1a1111a956cf646a5bb8a96e4f6a2bb1f3ae75c3))


### Documentation

* add HTTP API, configuration, architecture and operations references ([2083966](https://github.com/Zebradil/sito/commit/2083966470993d427910cb839089562f15fc7e4c))
* capture sito design as CONTEXT + ADRs ([edfa682](https://github.com/Zebradil/sito/commit/edfa682b22f29710f72aea3f20dfa563e52fcc50))
* expand rustdoc across all modules ([b1f07ac](https://github.com/Zebradil/sito/commit/b1f07ac4e4478ec0b314197900e4252e112f015c))
* note missing info-level per-request logging ([8fbf418](https://github.com/Zebradil/sito/commit/8fbf418b12919e26276f4b4ebf8128ff17b13d3d))
* record deferred auth-gated upstream support ([6c66bcf](https://github.com/Zebradil/sito/commit/6c66bcfde427812e7147a7b00913c56c39f6267c))
