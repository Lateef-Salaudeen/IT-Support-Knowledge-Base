# How I Fix No Internet Connection

## Problem

The PC is connected to Wi-Fi or a cable, but websites will not open. Or the PC cannot connect at all.

## First, I find the size of the problem

- Do other devices have internet? If none do, I check the router and the internet provider.
- Does only one website fail? Then it may not be the network.
- Does only this PC fail? Then I work on the PC.

## My steps

1. **I check the basics.** Wi-Fi is on, Airplane mode is off, the cable is plugged in, and the router lights look normal.
2. **I restart the router and modem.** I unplug for 30 seconds, plug back in, and wait 2 minutes. Then I restart the PC.
3. **I reconnect to Wi-Fi.** I choose the network > Forget, then connect again with the password.
4. **I check the IP address.** I open Command Prompt and run `ipconfig /all`. An address starting with `169.254` means the PC got no address from the router. I run:
   ```
   ipconfig /release
   ipconfig /renew
   ```
5. **I test step by step with ping.** Where it fails shows the cause.
   ```
   ping 127.0.0.1        (the PC's own network card)
   ping <gateway IP>     (the router; see Default Gateway in ipconfig)
   ping 8.8.8.8          (the internet)
   ping google.com       (DNS)
   ```
   - Gateway fails: Wi-Fi, cable or router problem.
   - 8.8.8.8 works but google.com fails: DNS problem.
6. **I fix DNS.** I run `ipconfig /flushdns`. If it still fails, I set DNS to `8.8.8.8` and `1.1.1.1` in the adapter's IPv4 settings.
7. **I turn off VPN and proxy.** Settings > Network & internet > Proxy. I switch off any proxy that is not needed.
8. **I reset the network stack.** In Command Prompt as administrator I run `netsh winsock reset` and `netsh int ip reset`, then restart.
9. **I update or reinstall the network driver.** Device Manager > Network adapters > right-click the adapter. I try Update driver, or Uninstall device and restart.
10. **Last resort.** Settings > Network & internet > Advanced network settings > Network reset.

## When to escalate

- No device in the building has internet. I call the internet provider.
- The router lights show a fault.
- The network adapter is missing from Device Manager (possible hardware fault).

## How I help prevent it

- Restart the router on a regular schedule.
- Keep network drivers updated from the maker's website.
- Keep the router and provider details written down for fast support calls.
