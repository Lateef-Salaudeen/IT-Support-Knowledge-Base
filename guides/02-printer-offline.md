# Fix: Printer Shows Offline or Will Not Print

## Problem

A printer shows "Offline", or documents are sent but nothing prints. Jobs may stay stuck in the queue.

## Common causes

- Printer is off, asleep or showing an error
- Loose USB cable, or the printer lost its Wi-Fi or network connection
- Stuck print jobs
- "Use Printer Offline" is turned on
- The printer's IP address changed
- A bad driver
- The Print Spooler service stopped

## Steps to fix

1. **Check the printer.** Power on, paper loaded, no error lights, no paper jam.
2. **Restart the printer and the PC.**
3. **Check the connection.**
   - USB: try another cable and another port.
   - Network or Wi-Fi: print a network configuration page from the printer and note its IP address. Then on the PC open Command Prompt and run `ping <printer IP>`. If there is no reply, the problem is the network, not the PC.
4. **Turn off offline mode.** Settings > Bluetooth & devices > Printers & scanners > choose the printer > Open print queue. In the Printer menu, untick "Use Printer Offline".
5. **Clear stuck jobs and restart the spooler.** Open Command Prompt as administrator and run:
   ```
   net stop spooler
   del /Q /F /S "%systemroot%\System32\spool\PRINTERS\*.*"
   net start spooler
   ```
6. **Check the port.** Printer properties > Ports. If the printer's IP changed, update the port (Configure Port) with the new IP.
7. **Reinstall the driver.** Remove the printer, download the latest driver from the maker's website, install it, then add the printer again.
8. **Run the troubleshooter.** Settings > System > Troubleshoot > Other troubleshooters > Printer.

## When to escalate

- The printer cannot get an IP address.
- The printer shows a hardware error code.
- The problem comes back every few days (often an IP address change).

## How to prevent it

- Give the printer a fixed IP address, or a DHCP reservation on the router.
- Keep drivers from the maker's website.
- Turn off power-saving settings that disconnect the printer from Wi-Fi.
