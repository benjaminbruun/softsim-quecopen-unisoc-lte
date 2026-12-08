# Changelog

## [1.2.0](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/compare/v1.1.0...v1.2.0) (2026-12-08)


### Features

* bump onomondo-uicc to v2.5.0 with REFRESH ([#72](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/issues/72)) ([c28ada2](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/commit/c28ada24b680ef2918e6a7064c758f275d05aaec))
* bump to onomondo-uicc v2.1.0 ([#10](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/issues/10)) ([85afce2](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/commit/85afce29e4e053ead987606fe2b9aa0eb4d4748e))
* intoduce sim type selector at cmd ([#6](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/issues/6)) ([6917d87](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/commit/6917d879b37d500aa2d14fb6a5473726f244db52))
* introduce EC200U-EU support ([#5](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/issues/5)) ([1d1e38f](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/commit/1d1e38fc545571956ea8bd585e00acb3b8749cf2))


### Bug Fixes

* name the APDU log subsystem ([#62](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/issues/62)) ([f46d7a2](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/commit/f46d7a21ab1e280c097d198bd091e827c765754f))
* reset the card on a SIM reset ([#64](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/issues/64)) ([26b7719](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/commit/26b771954db88dbd153d033fcacca9f68d8ee72c))
* utilize new onomondo-uicc v2.1.0 provisioning utils ([#18](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/issues/18)) ([d30e130](https://github.com/benjaminbruun/softsim-quecopen-unisoc-lte/commit/d30e1305b72544ad486feec6349ab8af4328af95))

## [1.1.0](https://github.com/onomondo/softsim-quecopen-unisoc-lte/compare/v1.0.0...v1.1.0) (2026-05-29)


### Features

* bump to onomondo-uicc v2.1.0 ([#10](https://github.com/onomondo/softsim-quecopen-unisoc-lte/issues/10)) ([85afce2](https://github.com/onomondo/softsim-quecopen-unisoc-lte/commit/85afce29e4e053ead987606fe2b9aa0eb4d4748e))


### Bug Fixes

* utilize new onomondo-uicc v2.1.0 provisioning utils ([#18](https://github.com/onomondo/softsim-quecopen-unisoc-lte/issues/18)) ([d30e130](https://github.com/onomondo/softsim-quecopen-unisoc-lte/commit/d30e1305b72544ad486feec6349ab8af4328af95))

## [1.0.0](https://github.com/onomondo/softsim-quecopen-unisoc-lte/releases/tag/v1.0.0) (2025-05-08)

### Initial Version

* Initial SoftSIM integration for Quectel QuecOpen LTE01R03A07_C_SDK_U ([ecf9242](https://github.com/onomondo/softsim-quecopen-unisoc-lte/commit/ecf92422a5d596b47397ada7abc50b6e927b0ecb))

### Features

* SoftSIM (onomondo-uicc) integration as a static library built against the QuecOpen SDK
* QuecOpen SDK patches for vSIM support (`reformat_filesystem_during_download`, `ql-config`, `vsim-cmake`, `build_all`)
* vSIM core images for EG912UGL-AA, EG912UEAL-AC, EG915UEU-AB, and EG915ULA-AB
* Docker build environment for reproducible SDK builds
