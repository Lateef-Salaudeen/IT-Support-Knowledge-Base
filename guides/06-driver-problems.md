# How I Fix Driver Problems on Windows

## Problem

A device does not work: no sound, no Wi-Fi, wrong screen resolution, a USB device not found, or a yellow warning sign in Device Manager.

## My steps

1. **Open Device Manager.** I right-click Start > Device Manager and look for a yellow triangle or an "Unknown device".
2. **Read the error.** I right-click the device > Properties. The Device status box shows the error code (for example Code 10, 28 or 43).
3. **Create a restore point** before I change drivers.
4. **Check Windows Update.** Settings > Windows Update > Advanced options > Optional updates > Driver updates.
5. **Update the driver.** Right-click the device > Update driver > Search automatically.
6. **Use the maker's driver.** I go to the website of the PC maker (for a laptop) or the device maker, enter the model or serial number, and download the driver. If I do not know the device, I use Properties > Details > Hardware Ids.
7. **Roll back** if the problem began after an update. Properties > Driver > Roll Back Driver.
8. **Remove and reinstall.** Right-click the device > Uninstall device. If shown, I tick the option to delete the driver software. Then I restart and let Windows install it again.
9. **No internet because the network driver is missing.** I download the driver on another PC and copy it over with a USB drive.
10. **Test the device** after the fix, and check that it still works after a restart.

## When to escalate

- The same error returns after a clean driver install. The device may be faulty.
- Code 43 on a USB device. I try another port and cable first, then another PC.
- The device does not appear anywhere. I check the BIOS and the physical connection.

## How I help prevent it

- Download drivers only from the official maker's website.
- Do not use "driver updater" programs from unknown sources.
- Create a restore point before big driver or Windows changes.
