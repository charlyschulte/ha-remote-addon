# Changelog

## 0.2.2

- Works on the Raspberry Pi 3 (32-bit `armv7`) and other small boards: the
  add-on is now downloaded as a ready-made image for `amd64`, `aarch64` and
  `armv7` instead of being compiled on the device, so installing and updating
  is fast and no longer runs out of memory.

## 0.2.1

- Waits up to 90 seconds for Home Assistant during startup instead of
  guessing the port while Home Assistant is still booting.
- If the port was detected automatically and Home Assistant refuses
  connections, the add-on re-checks ports 8123 and 80 and switches to the
  one that answers. A manually configured `ha_port` is never changed.

## 0.2.0

- Pages with large responses (history, logbook, HACS, big dashboards) no
  longer hang.
- One large download (camera stream, backup, video) no longer blocks the rest
  of Home Assistant: streamed downloads use flow control.
- The tunnel sends keepalive pings and detects dead connections, so it no
  longer drops every few minutes behind proxies with idle timeouts.
- Redirects from Home Assistant (e.g. My Home Assistant links, HACS) are
  passed to the browser instead of being followed inside the add-on.
- Encoded characters in URLs (`%2F`) are preserved.
- Websockets open without delaying other requests; terminal add-ons that use
  websocket subprotocols work through the tunnel.
- New option **Allow forwarding to other services**: subdomains configured in
  the HA Remote dashboard can forward to other devices in your local network.
- Clearer log messages, faster reconnects and a clean shutdown when the
  add-on is stopped.
