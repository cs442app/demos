# main.dart Companion Note

## Purpose
This file is the switchboard for five paired performance demos.

## Flow
Each demo has a Broken and Fixed app. The top commented `runApp()` calls show the available choices. The active call currently launches `MemoryLeakFixedApp`.

## Key APIs
- `runApp`: selects the app shown on screen.
- `LayoutInefficiency*`, `ImageDecode*`, `ExcessiveRebuilds*`, `CpuHotspot*`, `MemoryLeak*`: paired demonstrations.
- Profile mode and DevTools: measure the visual and frame differences.

## Expected behavior
Changing only the active `runApp()` call should switch to the intended pathology or fix. Profiling should show better layout, decode, rebuild, CPU, or memory behavior in Fixed variants.

## Common beginner mistakes
- Leaving more than one `runApp()` call active.
- Profiling in debug mode and expecting representative performance.
- Comparing Broken and Fixed on different devices or traces.

## Practice ideas
- Run each pair for 2–5 seconds in profile mode.
- Record the frame chart before and after the fix.
- Add labels that identify the active demo.
