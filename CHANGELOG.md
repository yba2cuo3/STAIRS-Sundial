# York STAIRS Sundial Simulator change log

This log records user-visible changes by release. GitHub’s commit history contains the individual edits.

## Unreleased

<!-- Add changes here under Added, Changed or Fixed. On release, move them under the new version and date. -->

## v1.0.2 — 2027-01-01

### Fixed

- Restored blurred and partially transparent foliage throughout the York campus panorama.
- Sharpened the stadium, floodlights and surrounding trees.
- Corrected patchy areas of lawn near the observatory.

### Added

- The simulator version now appears beside the location beneath the page title.

### Notes

- The campus orientation and default viewing position remain unchanged.
- All existing mobile performance optimizations remain in place. The higher-quality panorama adds about 0.93 MB to the standalone HTML file.
- The astronomical calculations, optical geometry and reading accuracy remain unchanged.

## v1.0.1 — 2026-12-29

### Changed

- Made the 3D light path thicker and changed both the path and its arrow from gold to bright red so they are easier to follow during daylight playback.

## v1.0.0 — Initial public release

First numbered release following development of the simulator. Earlier development commits remain in the repository history.

### Included

- Interactive 3D sundial, campus surroundings, scale figure and moving shadows.
- Toronto date and civil time settings, solar alignment, manual handwheel and Sun tracking.
- Daylight playback with 1, 3, 5 or 10 minute steps.
- Magnified time band, automatic and manual reading limits, and a 3D light path.
- Adaptive mobile rendering while moving the time slider and handwheel.

### Reading limitations

Some settings produce no qualifying reading. See the [2027 simulation study](docs/accuracy-2027.md) for dates, test conditions and measured errors.
