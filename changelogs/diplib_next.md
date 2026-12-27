---
layout: post
title: "Changes DIPlib 3.x.x"
date: 2020-00-00
---

## Changes to *DIPlib*

### New functionality

- Added the *DIPlib*-*Qt* interface in the header file `dip_qimage_interface.h`, with namespace `dip_qimage`.
  See [PR #233](https://github.com/DIPlib/diplib/pull/233).

- Added `dip::Polygon::CentroidDiameter()`.
  See [PR #235](https://github.com/DIPlib/diplib/pull/235).

- Added new measurement feature `"CentroidDiameter"`.
  See [PR #232](https://github.com/DIPlib/diplib/pull/232).

- Measurement features can now have aliases. The alias can be used anywhere of its canonical name to refer
  to the feature, and one does not need to be consistent about which of the names is used. Adds
  `dip::Measurement::FeatureInformation::aliases`.

- The "Gravity" measurement feature now has an alias "GreyCenter". The "Size" measurement feature now has
  aliases "Area" and "Volume". The "GreySize" measurement feature now has aliases "GreyArea" and "GreyVolume".

- Added `dip::ChainCode::RefinedPolygon()` that takes a gray-scale image as input, and uses interpolation
  to produce a polygon that more accurately represents the object.
  See [Issue #234](https://github.com/DIPlib/diplib/issues/234).

- Added `dip::RefinePolygon()`, which moves the vertices of a polygon to align more precisely with the outline
  of an object.
  See [Issue #234](https://github.com/DIPlib/diplib/issues/234).

- Added `dip::SubPixelMeasurementTool`. This is similar to `dip::MeasurementTool`, but it works only on 2D
  images for size and shape features. It uses `dip::ChainCode::RefinedPolygon()` to find a more precise outline,
  and performs measurements on that outline. An overload to `Measure` directly takes polygons as input.
  See [Issue #234](https://github.com/DIPlib/diplib/issues/234), [Issue #241](https://github.com/DIPlib/diplib/issues/241).

- Added `dip::Polygon::Edges()` and `dip::Polygon::EdgeIterator`.

### Changed functionality

- The "Mass" measurement feature is renamed to "Sum", which should reduce confusion. "Mass" is an alias,
  so old code will continue to work as before.

### Bug fixes

- `dip::Polygon::FitEllipse()` swapped `majorAxis` and `minorAxis` (and returned the orientation of the minor axis
  and a NaN eccentricity) when the origin of the coordinate system was outside of the ellipse, which is the
  typical case for image coordinates.  
  See [issue #236](https://github.com/DIPlib/diplib/issues/236).

- `dip::ConvexHull` (and therefore `dip::Polygon::ConvexHull()`) produced a wrong hull if the polygon had
  repeated consecutive vertices. This caused wrong Feret diameters and convex area/perimeter measurements.

- `dip::GetSingleChainCode()` could hang with an unsuitably chosen start coordinate, though this never happened
  when `dip::GetImageChainCodes()` called that function.  
  See [issue #244](https://github.com/DIPlib/diplib/issues/244).

- `dip::Label()` would not always correctly handle the last pixel along the processing dimension.

### Updated dependencies

### Build changes




## Changes to *DIPimage*

### New functionality

- The `dip_measurement` object recognizes measurement feature aliases when indexing.

- Added function `fieldnamealiases` for inputs of type `dip_measurement`.

### Changed functionality

(See also changes to *DIPlib*.)

### Bug fixes

None, but see bugfixes to *DIPlib*.
(See also bugfixes to *DIPlib*.)

### Build and installation changes




## Changes to *PyDIP*

### New functionality

### Changed functionality

- The `FeatureInformation` named tuple that is output by `dip.Measurement.Features()` has an additional
  value `aliases`.

(See also changes to *DIPlib*.)

### Bug fixes

None, but see bugfixes to *DIPlib*.
(See also bugfixes to *DIPlib*.)

### Build and installation changes

- Upgraded to `manylinux_2_28` to generate the Linux wheels on PyPI. See [Issue #243](https://github.com/DIPlib/diplib/issues/243).
  This drops support for some old Linux distributions. You can still build *DIPlib* yourself on these old platforms.

- Stopped providing wheels for Intel Macs on PyPI. Intel Macs are no longer supported by Apple.
  You can still build *DIPlib* yourself on these old Macs.




## Changes to *DIPviewer*

### New functionality

### Changed functionality

### Bug fixes

### Build changes




## Changes to *DIPjavaio*

### New functionality

### Changed functionality

### Bug fixes

### Build changes
