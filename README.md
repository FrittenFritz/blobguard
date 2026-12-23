# BlobGuard

Automatic nozzle cleaning for Bambu Studio and OrcaSlicer prints.

Drop your sliced `.gcode.3mf` file into BlobGuard, choose a cleaning interval, and download a modified file with timed nozzle cleanings built in. Everything runs locally in your browser — your file never leaves your device.

**Use it here:** https://frittenfritz.github.io/blobguard/

## How it works

1. Slice your model in Bambu Studio or OrcaSlicer (for a Bambu Lab printer).
2. Export the sliced file: dropdown next to "Print plate" → "Export plate sliced file".
3. Drop the `.gcode.3mf` into BlobGuard and pick a cleaning interval (e.g. every 20 minutes of printing).
4. Download the modified file, open it in Bambu Studio and print — no re-slicing.

BlobGuard detects one vs. two nozzles, the filament per nozzle and a prime tower automatically. Each cleaning cools the nozzle to a filament-specific wipe temperature, wipes the pad, reheats, primes and wipes hot before returning to the part.

## Notes

- Bambu Lab printers only — the wipe commands are Bambu-specific. OrcaSlicer files work when sliced for a Bambu printer.
- A prime tower is recommended for the cleanest result, but not required.
- Generated files may take slightly longer to load when sent to the printer. That's normal.
- Beta: supervise the first cleaning.

## Disclaimer

BlobGuard inserts cleaning commands into modified G-code. Use at your own risk; no liability for printer damage, failed prints or other loss. The extra wipes can wear the rubber pad faster than usual.
