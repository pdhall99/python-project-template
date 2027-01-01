# Changelog

## [Unreleased]

### Added

- The README has a short-description paragraph after the one-line description, as a placeholder to replace with a paragraph saying what the project does and what sets it apart.
- The contributor guide gives the branch naming convention, `<type>/<short-description>`.

### Changed

- Ruff also checks for imperative docstring summaries (D401), relative imports (TID252) and `os.path` or `open()` calls that `pathlib` can replace (PTH).
  After updating, run `hatch check code` and fix what it reports.
- The starter test in new projects is named `test_package_imports`.
- Pinned versions match what Dependabot and hand updates have given existing projects: setup-uv 10.4.2, upload-pages-artifact 5.0.1, pyproject-fmt 2.31.6, Ruff 0.17.8, uv 0.14.0 and Pyrefly 1.5.3.
- New projects' copyright year defaults to 2027.
- The README's license line links only the license name, as in `[MIT](…/LICENSE) © Author`.

## [1.0.0] - 2026-11-25

### Added

- Initial public release

[Unreleased]: https://github.com/pdhall99/python-project-template/compare/1.0.0...HEAD
[1.0.0]: https://github.com/pdhall99/python-project-template/releases/tag/1.0.0
