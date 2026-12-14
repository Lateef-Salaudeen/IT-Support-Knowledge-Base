# How I Fix a Windows Blue Screen Error (BSOD)

## Problem

The PC shows a blue screen with a sad face and a stop code, then restarts. It may happen once, or again and again.

## Common causes

- A faulty or new driver
- A recent Windows update
- Bad RAM (memory)
- A failing hard drive or SSD
- Corrupt system files
- Overheating
- A newly added device

## My steps

1. **I write down the stop code.** Examples: `CRITICAL_PROCESS_DIED`, `IRQL_NOT_LESS_OR_EQUAL`, `INACCESSIBLE_BOOT_DEVICE`. I take a photo of the screen. The code tells me where to look.
2. **I restart the PC.** If it starts normally, I save the user's work first.
3. **I remove new hardware.** I unplug USB devices, external drives and anything added recently.
4. **I start in Safe Mode if it keeps crashing.** I hold `Shift` while I click Restart, then go to Troubleshoot > Advanced options > Startup Settings > Restart, and press `4`. If the PC cannot start, it opens the recovery menu on its own after 2 or 3 failed starts.
5. **I undo recent changes.**
   - Update: Settings > Windows Update > Update history > Uninstall updates.
   - Driver: Device Manager > right-click the device > Properties > Driver > Roll Back Driver.
6. **I repair system files.** I open Command Prompt as administrator and run:
   ```
   sfc /scannow
   DISM /Online /Cleanup-Image /RestoreHealth
   ```
7. **I check the disk.** In the same window I run `chkdsk C: /f`, then restart.
8. **I test the RAM.** I search for "Windows Memory Diagnostic", choose "Restart now", and read the result after the restart.
9. **I check heat.** I clean dust from the fans and vents and make sure the fans spin.
10. **I use System Restore** to go back to a date when the PC worked fine.
11. **Last resort:** Settings > System > Recovery > Reset this PC. I back up the files first.

## How I find the cause

- I open Event Viewer > Windows Logs > System and look for a `BugCheck` entry.
- Crash files are saved in `C:\Windows\Minidump`.

## When to escalate

- The same stop code returns after all steps.
- The memory test or disk check reports errors. I replace the faulty RAM or drive.
- The PC will not reach Safe Mode.

## How I help prevent it

- Install drivers from the maker's official website.
- Keep Windows updated, and keep free space on the drive.
- Shut down properly. Do not hold the power button unless the PC is frozen.
- Keep regular backups.
