# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased](https://github.com/LDeakin/rust_anari_sys/compare/v0.3.1+anari.0.17.0...HEAD)

## [0.3.1+anari.0.17.0](https://github.com/LDeakin/rust_anari_sys/releases/tag/v0.3.1+anari.0.17.0) - 2026-11-30

### Changed
- Bump `ANARI-SDK` to 0.17.0

## [0.3.0+anari.0.16.0](https://github.com/LDeakin/rust_anari_sys/releases/tag/v0.3.0+anari.0.16.0) - 2026-07-20

### Changed
- **Breaking**: Bump `ANARI-SDK` to 0.16.0
  - `AnariExtensions` field changes:
    - Added `ANARI_KHR_CAMERA_ROLLING_SHUTTER`
    - Added `ANARI_KHR_GEOMETRY_ISOSURFACE`
    - Added `ANARI_KHR_INSTANCE_TRANSFORM_ARRAY`
    - Added `ANARI_KHR_LIGHT_PRIMARY_VISIBILITY`
    - Added `ANARI_KHR_RENDERER_DENOISE`
    - Added `ANARI_KHR_SAMPLER_IMAGExD_CLAMP_TO_BORDER`
    - Renamed `ANARI_KHR_SPATIAL_FIELD_STRUCTURED_REGULAR_CUBIC` to `ANARI_KHR_SPATIAL_FIELD_STRUCTURED_REGULAR_FILTER_CUBIC`
    - Removed `ANARI_KHR_AREA_LIGHTS`
    - Fields have been reordered
 - Bump MSRV to 1.85

## [0.2.0+anari.0.15.0] - 2025-11-08

### Added
- Add trusted publishing

### Changed
- **Breaking**: Bump `ANARI-SDK` to 0.15.0
  - `ANARIExtensions` has new fields:
    - `ANARI_KHR_DATA_PARALLEL_MPI`
    - `ANARI_KHR_SPATIAL_FIELD_NANOVDB`
    - `ANARI_KHR_SPATIAL_FIELD_STRUCTURED_REGULAR_CUBIC`
    - `ANARI_KHR_SPATIAL_FIELD_UNSTRUCTURED`
  - `ANARIExtensions` fields have been reordered

## [0.1.8+anari.0.14.1] - 2025-06-18

### Changed
- Bump `ANARI-SDK` to 0.14.1

## [0.1.7+anari.0.14.0] - 2025-06-18

### Changed
- Bump `ANARI-SDK` to 0.14.0
- Bump `bindgen` to 0.72

### Fixed
- Include `Cargo.lock` and `/examples/` in releases

## [0.1.6+anari.0.13.1] - 2025-03-12

### Changed
- Bump `ANARI-SDK` to 0.13.1

## [0.1.5+anari.0.13.0] - 2025-03-08

### Changed
- Bump `ANARI-SDK` to 0.13.0

## [0.1.4+anari.0.12.1] - 2025-01-15

### Changed
- Bump `ANARI-SDK` to 0.12.1

### Fixed
- Anari version in README badge

## [0.1.3+anari.0.12.0] - 2025-01-10

### Changed
- Bump `ANARI-SDK` to 0.12.0
- Bump `bindgen` to 0.71

## [0.1.2+anari.0.11.1] - 2024-10-30

### Changed
 - Bump `ANARI-SDK` to 0.11.1

## [0.1.1+anari.0.11.0] - 2024-10-19

### Added
 - Add bindings for:
   - `frontend/anari_extension_utility.h`
   - `frontend/type_utility.h`
   - `ext/anari_debug.h`

### Changed
 - Bump `ANARI-SDK` to 0.11.0
 - Bump `bindgen` to 0.70
 - Set MSRV to 1.77

## [0.1.0+anari.0.10.0] - 2024-07-21

### Added

- Initial release of `anari_sys` with `ANARI-SDK` 0.10.0

[0.2.0+anari.0.15.0]: https://github.com/LDeakin/rust_anari_sys/releases/tag/v0.2.0+anari.0.15.0
[0.1.8+anari.0.14.1]: https://github.com/LDeakin/rust_anari_sys/releases/tag/v0.1.7+anari.0.14.1
[0.1.7+anari.0.14.0]: https://github.com/LDeakin/rust_anari_sys/releases/tag/v0.1.7+anari.0.14.0
[0.1.6+anari.0.13.1]: https://github.com/LDeakin/rust_anari_sys/releases/tag/v0.1.6+anari.0.13.1
[0.1.5+anari.0.13.0]: https://github.com/LDeakin/rust_anari_sys/releases/tag/v0.1.5+anari.0.13.0
[0.1.4+anari.0.12.1]: https://github.com/LDeakin/rust_anari_sys/releases/tag/v0.1.4+anari.0.12.1
[0.1.3+anari.0.12.0]: https://github.com/LDeakin/rust_anari_sys/releases/tag/v0.1.3+anari.0.12.0
[0.1.2+anari.0.11.1]: https://github.com/LDeakin/rust_anari_sys/releases/tag/v0.1.2+anari.0.11.1
[0.1.1+anari.0.11.0]: https://github.com/LDeakin/rust_anari_sys/releases/tag/v0.1.1+anari.0.11.0
[0.1.0+anari.0.10.0]: https://github.com/LDeakin/rust_anari_sys/releases/tag/v0.1.0+anari.0.10.0
