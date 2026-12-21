# Changelog

## [0.3.1](https://github.com/opsduty/opsduty-python/compare/0.3.0...0.3.1) (2026-12-21)


### Bug Fixes

* Do not block on rate limited heartbeat checkins ([#38](https://github.com/opsduty/opsduty-python/issues/38)) ([a475756](https://github.com/opsduty/opsduty-python/commit/a47575620b6acc6a1c887b8e94c2ae864a396925))

## [0.3.0](https://github.com/opsduty/opsduty-python/compare/0.2.7...0.3.0) (2026-11-10)


### ⚠ BREAKING CHANGES

* Support Python 3.15 and drop Python 3.12 ([#36](https://github.com/opsduty/opsduty-python/issues/36))

### Features

* Support Python 3.15 and drop Python 3.12 ([#36](https://github.com/opsduty/opsduty-python/issues/36)) ([35e8cf8](https://github.com/opsduty/opsduty-python/commit/35e8cf8e3de3b6906c96d6a0f43969042f281cbc))

## [0.2.7](https://github.com/opsduty/opsduty-python/compare/0.2.6...0.2.7) (2026-11-09)


### Bug Fixes

* Allow python-dateutil 4 ([#34](https://github.com/opsduty/opsduty-python/issues/34)) ([87de745](https://github.com/opsduty/opsduty-python/commit/87de745d92ebcd126a595433364934e7936607c8))

## [0.2.6](https://github.com/opsduty/opsduty-python/compare/0.2.5...0.2.6) (2026-10-26)


### Bug Fixes

* Upgrade opsduty-client to 0.1.0 ([#32](https://github.com/opsduty/opsduty-python/issues/32)) ([5b0e10e](https://github.com/opsduty/opsduty-python/commit/5b0e10e721616ca6c887b88329473d09a58f705e))

## [0.2.5](https://github.com/opsduty/opsduty-python/compare/0.2.4...0.2.5) (2026-03-27)


### Bug Fixes

* Support python 3.14 ([#30](https://github.com/opsduty/opsduty-python/issues/30)) ([bc434d7](https://github.com/opsduty/opsduty-python/commit/bc434d706b202a6e5bef575ff63e45af72feb0dc))

## [0.2.4](https://github.com/opsduty/opsduty-python/compare/0.2.3...0.2.4) (2025-07-07)


### Bug Fixes

* Add heartbeat flag to decorated function ([#27](https://github.com/opsduty/opsduty-python/issues/27)) ([0fce90b](https://github.com/opsduty/opsduty-python/commit/0fce90b8687ab08b7cc5f8c64ee778276b108b3e))

## [0.2.3](https://github.com/opsduty/opsduty-python/compare/0.2.2...0.2.3) (2025-07-02)


### Bug Fixes

* Fix import issues in heartbeat logic, and test command invoke ([#24](https://github.com/opsduty/opsduty-python/issues/24)) ([8371219](https://github.com/opsduty/opsduty-python/commit/83712194398c5654217dc64b3d4c28ae9b3d2f56))

## [0.2.2](https://github.com/opsduty/opsduty-python/compare/0.2.1...0.2.2) (2025-02-20)


### Bug Fixes

* Bump dependencies ([#22](https://github.com/opsduty/opsduty-python/issues/22)) ([eb84c60](https://github.com/opsduty/opsduty-python/commit/eb84c6016226bfa6956c8d55fcae0f100404490e))

## [0.2.1](https://github.com/opsduty/opsduty-python/compare/0.2.0...0.2.1) (2025-01-27)


### Bug Fixes

* Bump structlog version requirement to * ([#20](https://github.com/opsduty/opsduty-python/issues/20)) ([b4443d1](https://github.com/opsduty/opsduty-python/commit/b4443d1a2ad541264439cb0cc45e58d1ff3d86ba))

## [0.2.0](https://github.com/opsduty/opsduty-python/compare/0.1.2...0.2.0) (2024-11-07)


### Features

* **cli:** Add command to list schedule shifts ([#14](https://github.com/opsduty/opsduty-python/issues/14)) ([d1c34a6](https://github.com/opsduty/opsduty-python/commit/d1c34a6c2507161fa9a44c80d191a020334c3d3d))


### Bug Fixes

* Bump opsduty-python ([#15](https://github.com/opsduty/opsduty-python/issues/15)) ([a3abd74](https://github.com/opsduty/opsduty-python/commit/a3abd74001f4d94fd8c1bd6e1fbe23732ecaeb2f))

## [0.1.2](https://github.com/opsduty/opsduty-python/compare/0.1.1...0.1.2) (2024-09-26)


### Bug Fixes

* Allow use of an older pydantic version ([#12](https://github.com/opsduty/opsduty-python/issues/12)) ([1601906](https://github.com/opsduty/opsduty-python/commit/1601906e99ff144b950851381910fbc786e899b3))

## [0.1.1](https://github.com/opsduty/opsduty-python/compare/0.1.0...0.1.1) (2024-09-26)


### Bug Fixes

* Add --ignore-error flag to the checkin command ([#10](https://github.com/opsduty/opsduty-python/issues/10)) ([40892ea](https://github.com/opsduty/opsduty-python/commit/40892eadc4181444690d12f1f280019f4bb0c1c2))

## [0.1.0](https://github.com/opsduty/opsduty-python/compare/0.0.3...0.1.0) (2024-09-26)


### ⚠ BREAKING CHANGES

* Add cli application, and rename package to opsduty_python ([#6](https://github.com/opsduty/opsduty-python/issues/6))

### Features

* Add cli application, and rename package to opsduty_python ([#6](https://github.com/opsduty/opsduty-python/issues/6)) ([3f882cd](https://github.com/opsduty/opsduty-python/commit/3f882cd8ba71752ed22f48779fec8eb33f179385))
* Add heartbeat checkin, import and export scripts ([#9](https://github.com/opsduty/opsduty-python/issues/9)) ([c5beb4c](https://github.com/opsduty/opsduty-python/commit/c5beb4ce91e29d90e45cf0a033faf452bff21042))

## [0.0.3](https://github.com/opsduty/opsduty-python/compare/0.0.2...0.0.3) (2024-09-13)


### Bug Fixes

* Set has_heartbeat_checkin on decorated heartbeat functions ([#4](https://github.com/opsduty/opsduty-python/issues/4)) ([b87b99c](https://github.com/opsduty/opsduty-python/commit/b87b99c90c3f2ce28b75e106fe9c739db7ceca41))

## [0.0.2](https://github.com/opsduty/opsduty-python/compare/v0.0.1...0.0.2) (2024-07-16)


### Bug Fixes

* Add ci ([#1](https://github.com/opsduty/opsduty-python/issues/1)) ([47c1ed5](https://github.com/opsduty/opsduty-python/commit/47c1ed5979d585f11b5e23a6d8faf526d2deb4da))
