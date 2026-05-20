# Tips and Tricks

These habits make Cindr3D easier to use on real projects and shared printers.

![Cindr3D workflow overview](images/cindr3d-workflow-prepare.png)

## Quick Picks

| If you are... | Do this first |
|---------------|---------------|
| Modeling a new part | Fully constrain the first sketch |
| Importing an STL | Run mesh diagnostics before slicing |
| Tuning print quality | Calibrate first layer, temperature, flow, then retraction |
| Adding a printer | Test connection before Connect |
| Running a small farm | Assign filament profiles before queueing |

## Modeling

- Fully constrain sketches before adding features. Under-constrained sketches that drive features are a common source of rebuild surprises.
- Name bodies and components as you go. The component tree becomes much easier to scan.
- Use construction planes freely. They make later sketches easier to place and edit.
- Roll back the timeline before exploratory edits. You can roll forward again without losing later work.
- Use inspection tools before exporting or sending a model to Prepare.

## Slicing

- Pick a printer preset before committing to plate layout. Build volume and machine behavior affect what is safe to slice.
- Use the layer slider to inspect first layers, transitions, bridges, and support interfaces.
- Use G-code simulation before sending new post-processor output to a machine.
- Save settings bundles per filament or machine family so tuning is not lost when switching jobs.
- Use section view when dense toolpaths hide infill, walls, or support behavior.

## Printer Operation

- Star a default filament profile per printer so change-filament workflows start from the right material.
- Set max-temperature safety caps before commissioning a new printer.
- For USB printers, open the diagnostic console first and run `M115` to confirm port, baud, and board power.
- Save camera settings after a successful camera test. Dashboard previews read saved settings, not drafts.
- Customize each printer dashboard so frequent controls live in the first viewport.

## Print Farm

- Assign loaded spool profiles to printers before queueing multi-machine work.
- Use A/B comparison when choosing which machine should own a repeated job.
- Keep All Cameras open during busy shop periods for quick visual triage.
- Export layer-gallery evidence when debugging recurring defects.

## Related Pages

- [[Operator Runbooks]]
- [[Keyboard Shortcuts]]
- [[Print Farm Intelligence]]
- [[Printer Workflows]]
- [[Slicing and Print Preview]]
- [[Troubleshooting]]
