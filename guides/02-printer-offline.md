# How I Fix a Printer That Shows Offline or Will Not Print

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

## My steps

1. **I check the printer.** Power on, paper loaded, no error lights, no paper jam.
2. **I restart the printer and the PC.**
3. **I check the connection.**
   - USB: I try another cable and another port.
   - Network or Wi-Fi: I print a network configuration page from the printer and note its IP address. Then on the PC I open Command Prompt and run `ping <printer IP>`. If there is no reply, the problem is the network, not the PC.
4. **I turn off offline mode.** Settings > Bluetooth & devices > Printers & scanners > choose the printer > Open print queue. In the Printer menu, I untick "Use Printer Offline".
5. **I clear stuck jobs and restart the spooler.** I open Command Prompt as administrator and run:
   ```
   net stop spooler
   del /Q /F /S "%systemroot%\System32\spool\PRINTERS\*.*"
   net start spooler
   ```
6. **I check the port.** Printer properties > Ports. If the printer's IP changed, I update the port (Configure Port) with the new IP.
7. **I reinstall the driver.** I remove the printer, download the latest driver from the maker's website, install it, then add the printer again.
8. **I run the troubleshooter.** Settings > System > Troubleshoot > Other troubleshooters > Printer.

## When to escalate

- The printer cannot get an IP address.
- The printer shows a hardware error code.
- The problem comes back every few days (often an IP address change).

## How I help prevent it

- Give the printer a fixed IP address, or a DHCP reservation on the router.
- Keep drivers from the maker's website.
- Turn off power-saving settings that disconnect the printer from Wi-Fi.
