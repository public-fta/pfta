# Changelog


## [Unreleased]


## [v0.5.0] Shared model sampling (2026-12-29)

Added optional model property `sampling_type: Shared | Independent`.
**This is a breaking change for any fault tree in which multiple events
share a failure model that has at least one distributional parameter.**

- The default is `sampling_type: Shared`
  (failure model parameters are sampled once and shared between all events that use the model).
- Explicitly set `sampling_type: Independent` to get the behaviour of v0.4.2 or earlier
  (failure model parameters get sampled independently for each event that uses the model).

Many thanks to Phil Cook for his input on this topic.


## [v0.4.2] Christmas 2026 fixes (2026-12-28)

**NOTE:** v0.4.1 was cancelled because [`actions/download-artifact` documentation is a piece of shit][download-artifact-v5]

~~## [v0.4.1] Christmas 2026 fixes (2026-12-28)~~

- Fixed missing guard against empty `times` (specified as a lone comma)
- Fixed XML escape should only permit `&amp;`, `&lt;`, `&gt;`, `&apos;`, `&quot;` as named entities
- Fixed typo in comment for `gcd(AB, B, BCD, BD)` test
- Fixed typing issues (mostly with assertions)
- Bumped GitHub workflow actions versions (including Python to 3.13)


## [v0.4.0] Importance etc. (2025-05-20)

- Implemented importance output
- Implemented beta and gamma distributions
- Implemented fault tree property `computational_order` (`1` for rare approximation)
- Renamed `tolerance` to `computational_tolerance`
- Fixed partial sums should be initialised as float zero, not integer zero
- Converted `model_type` from string to enum
- Omitted/abbreviated irrelevant attributees in object representations


## [v0.3.2] Python 3.12 passing (2025-05-12)

- Fixed `test_descending_sum` failing in Python 3.12 due to [new use of Neumaier summation in `sum()`][python-3.12-other]
- Fixed incomplete `model_type` options in docs for events
- Fixed unformatted maths
- Improved docs


## [v0.3.1] Closed SVG paths (2025-05-12)

- Fixed AND/OR gate corner imperfection due to SVG paths not being closed
- Fixed minor coding style violations (including W605 invalid escape sequence `\#`)
- Fixed typos in maths
- Fixed typos in docs and improved clarity


## [v0.3.0] Proper NULL gates (2025-05-11)

- Implemented actual `NULL` gate (rather than have them be a visual form of a single-input OR/AND gate)
- Removed unused import `Iterable` in `common.py`
- Changed `<int>` to `<integer>` in documentation for consistency


## [v0.2.0] First reasonable (2025-05-10)

- Implemented VOTE gates
- Removed model type `Undeveloped`
- Added model types `True` and `False` (which trigger cut set simplification)
- Added event property `appearance: Basic | Undeveloped | House`
- Changed `E[q]`, `E[ω]` to sample size tooltip
- Made single-input gates show as null gates
- Improved graphics sizes


## [v0.1.0] First unstable (2025-05-09)

- First reasonably working version. Vote gates yet to be implemented.


[Unreleased]: https://github.com/public-fta/pfta/compare/v0.5.0...HEAD
[v0.5.0]: https://github.com/public-fta/pfta/compare/v0.4.2...v0.5.0
[v0.4.2]: https://github.com/public-fta/pfta/compare/v0.4.0...v0.4.2
[v0.4.0]: https://github.com/public-fta/pfta/compare/v0.3.2...v0.4.0
[v0.3.2]: https://github.com/public-fta/pfta/compare/v0.3.1...v0.3.2
[v0.3.1]: https://github.com/public-fta/pfta/compare/v0.3.0...v0.3.1
[v0.3.0]: https://github.com/public-fta/pfta/compare/v0.2.0...v0.3.0
[v0.2.0]: https://github.com/public-fta/pfta/compare/v0.1.0...v0.2.0
[v0.1.0]: https://github.com/public-fta/pfta/releases/tag/v0.1.0

[download-artifact-v5]: https://github.com/actions/download-artifact/issues/426
[python-3.12-other]: https://docs.python.org/3.12/whatsnew/3.12.html#other-language-changes
