# v1.45.6 · 2026-11-22

## [1.45.6](https://github.com/BaconDroid/rakuyomi/compare/v1.45.5...v1.45.6) (2026-11-22)


### Bug Fixes

* tolerate broken source lists and source files ([e1e33b4](https://github.com/BaconDroid/rakuyomi/commit/e1e33b4b559e55b35a668d04fda969e7d48477d4))

# v1.45.5 · 2026-11-19

## [1.45.5](https://github.com/BaconDroid/rakuyomi/compare/v1.45.4...v1.45.5) (2026-11-19)


### Bug Fixes

* bring back the review fixes from the upstream recovery PR ([13e64c0](https://github.com/BaconDroid/rakuyomi/commit/13e64c0dfe41e1b99690d9bb4c8d800f728d1114)), closes [yuuki-kagura/rakuyomi#9](https://github.com/yuuki-kagura/rakuyomi/issues/9)
* **downloader:** accept form feed as an HTML tag boundary ([093056d](https://github.com/BaconDroid/rakuyomi/commit/093056d89dd9ee422b121c2190c34e5d859a51b7)), closes [yuuki-kagura/rakuyomi#6](https://github.com/yuuki-kagura/rakuyomi/issues/6)
* **reader:** guard and short-circuit the ReadHistory path comparison ([dc7354d](https://github.com/BaconDroid/rakuyomi/commit/dc7354d7fac18a58ae480f7402804ce4ddaccaab)), closes [yuuki-kagura/rakuyomi#5](https://github.com/yuuki-kagura/rakuyomi/issues/5)

# v1.45.4 · 2026-11-17

## [1.45.4](https://github.com/BaconDroid/rakuyomi/compare/v1.45.3...v1.45.4) (2026-11-17)


### Bug Fixes

* address review findings on dead-backend recovery ([8d7dd01](https://github.com/BaconDroid/rakuyomi/commit/8d7dd01b02db21a14d16aea4eacbbd3818fed94c))
* gate cancel confirmation before dismissing and drop false worker recovery ([1d426c5](https://github.com/BaconDroid/rakuyomi/commit/1d426c5d0aaff927185c1bbe03352a38887792c2))
* harden backend recovery against PID reuse and local errors ([b0a27b4](https://github.com/BaconDroid/rakuyomi/commit/b0a27b4dabee780cafb6bc19ec82eb56f7988c6f))
* own the storage counter per directory and publish cancel before dismiss ([e48580f](https://github.com/BaconDroid/rakuyomi/commit/e48580f0795be75922f5ff22e57ad7e3e9c21ae4))
* recover backend state in the parent process ([c3a8384](https://github.com/BaconDroid/rakuyomi/commit/c3a83841ff7d302004253441588bd09b85a25ec8))
* recover from a silently dead backend and stop leaking temp files ([18e13aa](https://github.com/BaconDroid/rakuyomi/commit/18e13aa0e911b4f8c14e4de3407a8bec7f8b5900))
* replay only safe methods and drop the client-side socket unlink ([cd457a8](https://github.com/BaconDroid/rakuyomi/commit/cd457a81a41dc59cf967bdfccfe8cbd57ab116e2))
* require the plugin entry point before destructive cleanup ([78caa11](https://github.com/BaconDroid/rakuyomi/commit/78caa11a9969a8c913037f32404eeb25e9de436a))
* resolve plugin directory once before update renames it ([bbaebc9](https://github.com/BaconDroid/rakuyomi/commit/bbaebc987d907fdef207a680ea939113a9b3fcac))
* skip recovery after cancel and treat truncated HTTP as lost ([45c08ee](https://github.com/BaconDroid/rakuyomi/commit/45c08eeb01982ea6e098a4ec459d42d033eb6cde))
* stop replaying a failed task after backend recovery ([d002177](https://github.com/BaconDroid/rakuyomi/commit/d002177111f49cfb9e7371dccedb83272e310da2))

# v1.45.3 · 2026-11-07

## [1.45.3](https://github.com/BaconDroid/rakuyomi/compare/v1.45.2...v1.45.3) (2026-11-07)


### Bug Fixes

* **security:** address CodeRabbit review findings ([3d860c9](https://github.com/BaconDroid/rakuyomi/commit/3d860c96457335d101df76eca0a9829fc13c6193))
* **security:** resolve open code scanning alerts ([e80a09c](https://github.com/BaconDroid/rakuyomi/commit/e80a09ca1e25d4e9f0d4d28863fe02656c8abf0d))

# v1.45.2 · 2026-11-07

## [1.45.2](https://github.com/BaconDroid/rakuyomi/compare/v1.45.1...v1.45.2) (2026-11-07)


### Bug Fixes

* **download:** open the EPUB output read-write before patching its ZIP comment ([a27af1d](https://github.com/BaconDroid/rakuyomi/commit/a27af1ddcc69fcf12844fb336ec7f79dccfc1491))
* **download:** validate the ZIP end record before patching its comment ([2335267](https://github.com/BaconDroid/rakuyomi/commit/233526720f8989c6a0765870061483f6869cb8cb))
