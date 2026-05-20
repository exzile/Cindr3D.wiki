# Prepare Object Walkthrough

This page shows the Prepare workspace with an object loaded onto the build plate. The screenshots include full-page captures and cropped details so the main controls are easier to inspect.

## Object Loaded

The loaded model appears in the object list, on the build plate, and in the selected-object transform panel. The right side remains available for slicer settings.

![Cindr3D object loaded in Prepare](images/cindr3d-prepare-object-loaded-full.png)

## Object List

The object list tracks each plate object, dimensions, visibility, lock state, color, duplication, and removal.

![Cindr3D Prepare object list crop](images/cindr3d-prepare-object-list-crop.png)

## Build Plate and Transform Controls

The build plate crop shows the selected model, bounding box, move gizmo, transform panel, and printability card.

![Cindr3D Prepare build plate object crop](images/cindr3d-prepare-build-plate-object-crop.png)

The printability panel reports overhangs and gives a quick way to rerun checks after orienting or changing settings.

![Cindr3D Prepare transform and printability crop](images/cindr3d-prepare-transform-printability-crop.png)

## Slicer Settings

Slicer settings can be edited alongside the plate. Advanced mode exposes quality, line widths, mesh fixes, wall behavior, top/bottom settings, infill, and more.

![Cindr3D Prepare slicer settings crop](images/cindr3d-prepare-slicer-settings-crop.png)

The active printer and filament profiles are set from the Prepare ribbon. For the printer profile creation flow, see [[Prepare Profiles and Printer Creation]].

## Auto Arrange

Auto Arrange can reposition plate objects before slicing. For a single object, the result is subtle but still useful as part of the preparation flow.

![Cindr3D Prepare auto arranged object](images/cindr3d-prepare-auto-arranged.png)

## Sliced Preview

After slicing, the Preview tab shows generated toolpaths on the plate with color-coded move types, layer controls, and print summary controls.

![Cindr3D Prepare preview full](images/cindr3d-prepare-preview-full.png)

The cropped toolpath view focuses on the sliced object and layer range slider.

![Cindr3D Prepare preview toolpath crop](images/cindr3d-prepare-preview-toolpath-crop.png)

The layer slider lets users inspect a layer range without leaving the preview.

![Cindr3D Prepare layer slider crop](images/cindr3d-prepare-layer-slider-crop.png)

## G-code Inspection

The G-code panel opens under the preview and follows the selected layer. It includes line numbers, syntax-highlighted moves, progress comments, object labels, and breakpoint buttons.

![Cindr3D Prepare G-code panel](images/cindr3d-prepare-gcode-panel.png)

For a focused walkthrough of breakpoints, simulation playback, scrubbing, and section view, see [[G-code Preview Simulation and Breakpoints]].
