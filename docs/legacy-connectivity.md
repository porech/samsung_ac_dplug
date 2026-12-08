# Keep legacy Samsung air conditioners connected to Wi-Fi

The Home Assistant integration controls the unit over DPLUG on TCP port 2878.
Some older Samsung Wi-Fi modules also perform a periodic check against Samsung's
retired Smart Appliance service. If that check fails, affected firmware can leave
and rejoin Wi-Fi repeatedly. Home Assistant then loses its local connection and
may show the device as unavailable or fail to finish setup. Reports and captures
are collected in [issue #33](https://github.com/porech/samsung_ac_dplug/issues/33).

## Option 1 — Block Internet access for the unit

Use your router's firewall or parental controls to block Internet access for
the air conditioner's IP or MAC address. Keep local network access between
Home Assistant and the unit, including TCP 2878, and allow the unit to reach
its local DHCP and DNS services. A firewall rule that rejects WAN traffic
worked on the affected unit reported in issue #33. The Wi-Fi LED may keep
blinking even while the unit remains reachable from Home Assistant.

## Option 2 — Answer the connectivity check locally

1. Check your DNS or router logs to identify the hostname the unit uses for its
   connectivity check. Our three `RAC_2013` units (firmware `01538A140403`)
   use `device-auth.samsungsmartappliance.com` after discovery. An
   `AR09FSSSCWKN` in issue #33 used `s1.samsungsmartappliance.com`. This
   hostname can vary by model or firmware.
2. On the resolver the unit uses, add a local A record for that hostname
   pointing to a LAN HTTP server, such as a Caddy instance. The unit can keep
   its normal gateway.
3. On port 80, serve `GET /OpenAPI/service/cerm/device/test` at that hostname.
   Match the case of the path. Return HTTP `200 OK`, content type
   `binary/octet-stream`, and exactly 13 body bytes, `Test Success\n`
   (one LF after `Success`). Serve the request directly over HTTP and turn off
   any HTTP-to-HTTPS redirect for this hostname. In our capture, Caddy sent a
   TLS `protocol_version` alert on port 443 before the module fell back to
   plain HTTP. If yours tries HTTPS first, check that it reaches the HTTP
   listener afterward.
4. Restart the air conditioner so it picks up the DNS change and opens a new
   connection. Look for repeated successful requests in the server logs and
   verify that Home Assistant can read state and send a command.

We verified the local DNS and HTTP setup after restarting all three already
configured units with their normal gateway. The test covered the periodic
connectivity check. A cold boot with all Samsung services unreachable,
including discovery and OTN, remains unverified.
