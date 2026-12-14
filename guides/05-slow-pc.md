# How I Fix a Slow Windows PC

## Problem

The PC takes long to start, programs open slowly, or everything freezes for a few seconds.

## My steps

1. **Find what is using the resources.** I press `Ctrl + Shift + Esc` to open Task Manager and look at CPU, Memory and Disk. I sort by the column that is high to see which program is the cause.
2. **Restart the PC.** Many slow PCs have not been restarted for weeks.
3. **Cut startup programs.** In Task Manager > Startup apps, I disable programs I do not need at start.
4. **Check free disk space.** Settings > System > Storage. I remove temporary files and unused programs. I try to keep at least 15 to 20 percent of the drive free.
5. **Check for updates.** A Windows update running in the background can slow the PC for a while. I let it finish.
6. **Scan for malware.** Windows Security > Virus & threat protection > Scan options > Full scan.
7. **Check the browser.** I remove extensions I do not use and close extra tabs.
8. **Check the power plan.** Control Panel > Power Options. A laptop on Power saver runs slower.
9. **Check the hardware.**
   - Memory staying above about 80 percent all the time means the PC needs more RAM.
   - A hard drive (HDD) at 100 percent disk use is a common cause. I run `chkdsk` and check the drive's health.
   - Dust and heat make the PC slow itself down. I clean the fans and vents.
10. **Last resort.** Settings > System > Recovery > Reset this PC. I back up the files first.

## The upgrade with the biggest effect

Replacing an HDD with an SSD is usually the biggest speed gain for an older PC. I back up the data and clone or reinstall.

## When to escalate

- Disk errors or a clicking drive. I back up the data at once and replace the drive.
- The PC is still slow after a clean reset. That points to hardware.
- The PC is too old to run the current Windows version well.

## How I help prevent it

- Keep Windows and drivers updated.
- Install only the programs that are needed.
- Restart the PC regularly.
- Keep regular backups.
