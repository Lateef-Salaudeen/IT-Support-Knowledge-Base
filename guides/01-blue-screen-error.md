# Fix: Windows Blue Screen Error (BSOD)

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

## Steps to fix

1. **Write down the stop code.** Examples: `CRITICAL_PROCESS_DIED`, `IRQL_NOT_LESS_OR_EQUAL`, `INACCESSIBLE_BOOT_DEVICE`. Take a photo of the screen. The code tells you where to look.
2. **Restart the PC.** If it starts normally, save your work first.
3. **Remove new hardware.** Unplug USB devices, external drives and anything added recently.
4. **Start in Safe Mode if it keeps crashing.** Hold `Shift` while you click Restart, then go to Troubleshoot > Advanced options > Startup Settings > Restart, and press `4`. If the PC cannot start, it opens the recovery menu on its own after 2 or 3 failed starts.
5. **Undo recent changes.**
   - Update: Settings > Windows Update > Update history > Uninstall updates.
   - Driver: Device Manager > right-click the device > Properties > Driver > Roll Back Driver.
6. **Repair system files.** Open Command Prompt as administrator and run:
   ```
   sfc /scannow
   DISM /Online /Cleanup-Image /RestoreHealth
   ```
7. **Check the disk.** In the same window run `chkdsk C: /f`, then restart.
8. **Test the RAM.** Search for "Windows Memory Diagnostic", choose "Restart now", and read the result after the restart.
9. **Check heat.** Clean dust from the fans and vents. Make sure the fans spin.
10. **Use System Restore** to go back to a date when the PC worked fine.
11. **Last resort:** Settings > System > Recovery > Reset this PC. Back up your files first.

## Find the cause

- Open Event Viewer > Windows Logs > System and look for a `BugCheck` entry.
- Crash files are saved in `C:\Windows\Minidump`.

## When to escalate

- The same stop code returns after all steps.
- The memory test or disk check reports errors. Replace the faulty RAM or drive.
- The PC will not reach Safe Mode.

## How to prevent it

- Install drivers from the maker's official website.
- Keep Windows updated, and keep free space on the drive.
- Shut down properly. Do not hold the power button unless the PC is frozen.
- Keep regular backups.
