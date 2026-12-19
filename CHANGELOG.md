# Changelog

## [Unreleased]

### Changed

- Ruff also checks for imperative docstring summaries (D401), relative imports (TID252) and `os.path` or `open()` calls that `pathlib` can replace (PTH).
  After updating, run `hatch check code` and fix what it reports.
- The starter test in new projects is named `test_package_imports`.

## [1.0.0] - 2026-11-25

### Added

- Initial public release

[Unreleased]: https://github.com/pdhall99/python-project-template/compare/1.0.0...HEAD
[1.0.0]: https://github.com/pdhall99/python-project-template/releases/tag/1.0.0
