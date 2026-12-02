# WT32-ETH01 PLC Bridge

Wireless access to a Siemens S7-1200 through a WT32-ETH01 (ESP32 + LAN8720A), following the [implementation plan](wt32_eth01_proxy_arp_l2_bridge_implementation_plan.md). Built with ESP-IDF **v6.1**. One setting chooses the mode: *menuconfig → WT32 PLC Bridge → Bridge mode*.

| Mode | What it does | Laptop joins | Plan phase |
| :-- | :-- | :-- | :-- |
| **A: MAC clone** (default) | The ESP32 joins your existing Wi-Fi **using the PLC's MAC address**, so the PLC appears on that network like any other client. Frames pass through unmodified. A separate setup access point serves status, settings and firmware updates. | Your normal Wi-Fi network | Phases 3 (verified 2026-10-17) and 4 |
| **0: own access point** | ESP-IDF's `eth2ap` example, unchanged: the ESP32 runs its own WPA2 network bridged to the RJ45 port. | The bridge's network, with a static IP | Phase 2 (verified 2026-10-17) |

## Files

| File | Contents |
| :-- | :-- |
| `main/bridge_main.c` | Mode A: PLC MAC discovery, station MAC cloning, forwarding in both directions, reconnects, setup access point, watchdog, statistics |
| `main/bridge_frames.c` / `.h` | Mode A: Ethernet/ARP frame parsing and building |
| `main/bridge_config.c` / `.h` | Mode A: settings saved in NVS (Wi-Fi network, PLC IP, setup password, other devices) |
| `main/bridge_nat.c` / `.h` | Mode A: other devices on the switch, under the PLC's MAC (MAC-NAT) |
| `main/bridge_pnio.c` / `.h` | Mode A: PROFINET IO devices on the Wi-Fi side, for the PLC's cyclic data and alarms |
| `main/bridge_web.c`, `main/web/index.html` | Mode A: setup page and its JSON API, firmware upload |
| `main/bridge_console.c` | Mode A: serial console commands |
| `partitions.csv` | Two 1.9 MB app slots for firmware updates over Wi-Fi |
| `main/ethernet_example_main.c` | Mode 0: verbatim from ESP-IDF v6.1 `examples/network/eth2ap`, so you can diff it against upstream |
| `main/Kconfig.projbuild` | Mode selection and the options for each mode |
| `main/CMakeLists.txt` | Compiles only the selected mode's sources |
| `main/idf_component.yml` | `espressif/ethernet_init ^1.4.1`, which pulls in the LAN87xx PHY driver on IDF 6.x |
| `sdkconfig.defaults` | WT32-ETH01 board settings, mode settings, Wi-Fi buffers, 1 ms FreeRTOS tick, 4 MB flash. No passwords |
| `sdkconfig.secrets.example` | Template for `sdkconfig.secrets`, the passwords file (not in git) |

## WT32-ETH01 settings

| Option | Value | Why |
| :-- | :-- | :-- |
| `CONFIG_ETHERNET_PHY_INTERFACE_RMII` / `CONFIG_ETHERNET_RMII_CLK_INPUT` | y | LAN8720A over RMII, 50 MHz clock fed from the board's oscillator |
| `CONFIG_ETHERNET_RMII_CLK_GPIO` | 0 | Clock input pin (also a boot strapping pin) |
| `CONFIG_ETHERNET_PHY_LAN87XX` | y | LAN8720A PHY |
| `CONFIG_ETHERNET_PHY_ADDR` | 1 | Fixed by the board's strapping |
| `CONFIG_ETHERNET_MDC_GPIO` / `CONFIG_ETHERNET_MDIO_GPIO` | 23 / 18 | Management interface |
| `CONFIG_ETHERNET_PHY_RST_GPIO` | -1 | No PHY reset line |
| `CONFIG_ETHERNET_BOARD_SPECIFIC_INIT_DEFAULT` + `CONFIG_ETHERNET_EXT_OSC_EN_GPIO_NUM` | y / 16 | `ethernet_init` drives GPIO16 high in the EMAC low-level init hook, before the EMAC reset. The oscillator stays off during boot, so GPIO0 strapping works |
| `CONFIG_ESPTOOLPY_FLASHSIZE_4MB` | y | The module has 4 MB of flash |

## Requirements

- **ESP-IDF v6.1.** ESP-IDF **5.5.0 and 5.5.1 will not work**: `espressif/ethernet_init` rejects them during dependency resolution.
- A 3.3 V USB-to-TTL adapter, and a 5 V (≥ 1 A) supply for the board.

### On this PC

- **Install:** ESP-IDF v6.1 is at `C:\Users\Storm\esp\v6.1\esp-idf`, next to 5.5.1. It shares the tools folder `C:\Users\Storm\.espressif` and has its own Python environment, `idf6.1_py3.11_env`.
- **Plain PowerShell terminal:** put Espressif's bundled Python 3.11 first on `PATH` before running `export.ps1`. Otherwise the script picks up the system Python 3.14 and fails:

  ```powershell
  $env:IDF_TOOLS_PATH = "C:\Users\Storm\.espressif"; $env:PATH = "C:\Users\Storm\.espressif\tools\idf-python\3.11.2;$env:PATH"; . C:\Users\Storm\esp\v6.1\esp-idf\export.ps1
  ```

- **VS Code:** this project's `.vscode/settings.json` selects the v6.1 setup (registered in `C:\Users\Storm\.espressif\esp_idf.json`).
- **Last verified builds (2026-10-17):** ESP-IDF 6.1.0, `ethernet_init` 1.4.1, `lan87xx` 1.1.0 (see `dependencies.lock`). Mode A app 0xEB0E0 bytes (51 % of a 1.9 MB app slot free), Mode 0 app 0xAE170 bytes (2026-11-23).

## Changing settings

There are two layers:

1. **Build defaults:** `idf.py menuconfig` → *WT32 PLC Bridge*, or `sdkconfig.defaults`, plus `sdkconfig.secrets` for the passwords. Both files are only applied when no `sdkconfig` exists, so after editing one, delete `sdkconfig` or run `idf.py fullclean`.
2. **Saved settings (Mode A):** the Wi-Fi network, PLC IP and setup password set on the setup page or with the console are stored on the bridge. They **override the build defaults**, survive firmware updates, and take effect after a restart. `factory-reset` (console) erases them and goes back to the build defaults.

### Passwords

Passwords never go in `sdkconfig.defaults`. They live in **`sdkconfig.secrets`**, which git ignores and the build reads after `sdkconfig.defaults`, so its values win (see `CMakeLists.txt`). For a fresh clone:

```bash
cp sdkconfig.secrets.example sdkconfig.secrets
```

Then fill in the Wi-Fi password, the setup access point password and the Mode 0 password. The generated `sdkconfig` and `sdkconfig.old` contain the passwords too, and are ignored as well.

## Build & flash

```bash
idf.py build
```

```bash
idf.py -p COM6 flash monitor
```

If your adapter can't put the board into bootloader mode automatically:

1. Wire `TX0` → adapter RX, `RX0` → adapter TX, and GND ↔ GND. Power the board from its own 5 V supply.
2. Hold `IO0` at GND and power-cycle (or pulse `EN`) to enter the bootloader, then flash.
3. Release `IO0` from GND and reset to run.

## Mode A: PLC on your existing Wi-Fi

### 1. Configure

In `sdkconfig.defaults` and, for the password, `sdkconfig.secrets` (or menuconfig, or later the setup page):

| Option | Set to |
| :-- | :-- |
| `CONFIG_BRIDGE_STA_SSID` / `CONFIG_BRIDGE_STA_PASSWORD` | Your existing **2.4 GHz** network. The ESP32 can't use 5 GHz |
| `CONFIG_BRIDGE_PLC_IP` | The PLC's static IP (recommended), e.g. `192.168.8.50`. Empty = learn it from the PLC's traffic |
| `CONFIG_BRIDGE_FORWARD_DCP` | `y` (default): lets TIA Portal's "Accessible devices" scan try to reach the PLC over Wi-Fi |

### 2. Move the PLC into the network's subnet

In Mode A the PLC is a client on your network, so it needs an address there: unused, outside the router's DHCP pool. For example, a GL.iNet router defaults to `192.168.8.1/24` and hands out `.100`–`.249`, so `192.168.8.50` works:

- **IP address:** `192.168.8.50`, **mask** `255.255.255.0`
- **Router (gateway):** `192.168.8.1`. Only needed if the PLC must reach other subnets.

Set it in TIA Portal (device configuration → PROFINET interface → IP protocol) and download. Doing this through the Mode 0 bridge or a direct cable is fine. **The CPU must be in STOP for the new address to be applied**; check that it really changed before moving on. Then set `CONFIG_BRIDGE_PLC_IP` to the same address.

### 3. Check the router

- The SSID is available on **2.4 GHz** (not 5 GHz only).
- **Client isolation / AP isolation** is off, otherwise Wi-Fi clients can't reach each other (laptop ↔ PLC).
- After the bridge connects, the router's client list shows the **PLC's MAC address** (Siemens), not the ESP32's.

### 4. Expected log

```text
bridge: PLC IP 192.168.8.50
bridge: No cached PLC MAC - waiting for the PLC on Ethernet
bridge: PLC found: 28:63:36:xx:xx:xx at 192.168.8.50 - cloning its MAC onto the Wi-Fi station
bridge: Wi-Fi station started as 28:63:36:xx:xx:xx, joining "<your SSID>"
bridge: Wi-Fi connected to <AP MAC> on channel 6
bridge: Gratuitous ARP sent for 192.168.8.50
bridge: eth up, wifi up (rssi -52) | eth->wifi 120 (queue full 0, tx fail 0) | wifi->eth 340 (tx fail 0) | reconnects 0
```

The PLC MAC is cached in NVS, so on later boots Wi-Fi starts straight away (`Using cached PLC MAC …`) and the PLC is re-confirmed once Ethernet is up. If a different PLC is connected, its MAC is detected and the station restarts with the new one.

### 5. Test (plan tests 3–9, 10, 12–16)

The laptop stays on its normal Wi-Fi with automatic IP (undo any static IP from Mode 0 with `netsh interface ipv4 set address name="WiFi" dhcp`).

1. `arp -d *` (admin), then `ping 192.168.8.50`, then `arp -a`: the PLC's IP maps to the **PLC's own MAC**.
2. `Test-NetConnection 192.168.8.50 -Port 102` → `TcpTestSucceeded : True`.
3. TIA Portal: *Online access* → Wi-Fi adapter. Try *Update accessible devices* (DCP; works only if the router passes it). Otherwise type `192.168.8.50` as the target address. Go online, monitor, download.
4. Robustness: `ping -n 1000 192.168.8.50` (no loss), reboot the router (the bridge reconnects; ping resumes), power-cycle the PLC, power-cycle the bridge.

### 6. Other devices on the switch

With *Also bridge other devices on the switch* on (the default in `sdkconfig.defaults`; setup page checkbox; console `nat on|off`), any other **IPv4** device on the switch is reachable over Wi-Fi too, e.g. a Linux board without Wi-Fi. The PLC is unaffected: its frames still pass unmodified, including *Accessible devices*.

**How:** the access point only knows the PLC's MAC, so the bridge sends the other devices' frames under it. It rewrites the Ethernet source and ARP sender address on the way out, and on the way back picks the device by destination IP and restores its MAC. Devices are learned from their own traffic, kept in a table of up to 8 (`CONFIG_BRIDGE_NAT_MAX_DEVICES`), and announced again after every Wi-Fi reconnect.

**The device table is kept in flash (NVS).**
- **Survives:** a power cycle, a firmware update and a change of Wi-Fi network. After a restart the devices show as *not seen since restart* until they send something.
- **Removed:** with *Forget* on the setup page (one device, or all inactive ones), with `nat forget …` in the console, or with `factory-reset`. When the table is full, the device seen least recently makes room for a new one.
- **Forgetting a device that's still there is harmless:** it's learned again with its next frame.

PROFINET IO devices on Wi-Fi (section 7) are kept in RAM only and drop off after a minute of silence.

**Requirements:**
- **The PLC IP must be set.** It's how the bridge tells the PLC apart from the rest.
- **Give the devices static IPs** in the router's subnet, outside its DHCP pool. DHCP replies can't reach them this way.

**Example: Luckfox at `192.168.0.60`** (GL.iNet LAN `192.168.0.0/24`, router `192.168.0.254`). On the board, until you make it permanent in its network configuration:

```bash
ip addr add 192.168.0.60/24 dev eth0
```

```bash
ip route add default via 192.168.0.254
```

Use `192.168.0.254` as DNS server too, for internet access. The bridge logs `bridge_nat: Bridging device 192.168.0.60 (…)` as soon as the board sends anything. The device then appears under *Other devices* on the setup page and in `status`.

**Testing from the laptop:** unplug the laptop's Ethernet cable from the switch (or disable that adapter) first. Otherwise Windows reaches `192.168.0.60` over the cable and the test proves nothing. Then `ping 192.168.0.60` and `ssh root@192.168.0.60`. In `arp -a`, `192.168.0.60` shows the **PLC's** MAC, which is expected.

**Limitations:**
- **IPv4 only:** no IPv6, and no non-IP protocols for these devices.
- **One router client:** the router lists everything as one client (the PLC's MAC) with several IPs, so router features that work per MAC (filters, statistics) can't tell the devices apart.
- **Shared airtime:** all devices share the bridge's Wi-Fi link (roughly 10–20 Mbit/s). A large transfer by another device can slow PLC monitoring while it runs.

### 7. PROFINET IO devices on Wi-Fi

The PLC can run PROFINET IO devices that are themselves on the Wi-Fi network, such as the ESP32-P4 IO device in its Wi-Fi build (`CONFIG_BRIDGE_FORWARD_PNIO`, on by default):

- **Discovery and connection** pass as always: DCP, and the connection's UDP.
- **Cyclic data and alarms** from the PLC go to Wi-Fi only for devices that sent the PLC PROFINET frames over Wi-Fi in the last minute (`CONFIG_BRIDGE_PNIO_PEER_TIMEOUT_S`). A device does that when it answers the PLC's DCP Identify, before it connects. The PLC's traffic with IO devices on its own cable stays off the air.
- **The priority tag** (802.1Q, VLAN 0) on these frames is removed on the way to Wi-Fi; Wi-Fi has its own priority. Frames from Wi-Fi to the PLC pass as they arrive.

The log shows `PROFINET IO device on Wi-Fi: <MAC>` once per device, and in the 30-second status `PROFINET IO: eth->wifi … frames, … device(s) on Wi-Fi`. The same appears in `status` and on the setup page.

**Without this (before 2026-11-24):** the bridge passed only DCP from the PLC. The device connected, and its inputs reached the PLC, but:
- the PLC's outputs never arrived;
- the PLC's **alarm acknowledgements** never arrived. After each alarm the device aborted the connection, and the PLC showed *IO device failure*, recovered and failed again.

The device didn't notice the missing cyclic frames itself, because p-net's data hold timer only starts with the first one.

**Timing:** each frame crosses the radio twice (bridge → access point → device). In TIA Portal, give such a device a longer *Update time* (e.g. 32 ms) and more *Accepted update cycles without IO data* (e.g. 10), as in the P4 project's README. Fine for sensor values and slow outputs, never for fast or safety-related control.

## Mode A: setup page, console and firmware updates

### First flash with Phase 4

The partition table changed (two app slots), so the first Phase 4 flash must go over USB: `idf.py -p COM6 flash`. The settings area (NVS) keeps its place, so the cached PLC MAC survives and the bridge reconnects straight away. Later updates can go over Wi-Fi.

Set `CONFIG_BRIDGE_SETUP_AP_PASSWORD` in `sdkconfig.secrets` before flashing, or change it right afterwards on the setup page.

### Setup page

The bridge opens a separate WPA2 network, **`WT32-Bridge-Setup`**, and serves **http://192.168.4.1** on it:

- **Status:** Ethernet link, Wi-Fi (network, signal, channel), PLC MAC and IP, frame counters and drops, reconnects, uptime, last reset reason, free memory.
- **Devices:** a scrollable list of everything the bridge knows.
  - **Order:** the PLC first, then other devices on the switch (all addresses of one device in one row, most recently active first), then PROFINET IO devices on Wi-Fi.
  - **Each row shows:** status, MAC, frames to and from Wi-Fi, last seen.
  - **Tools:** *All / Active / Inactive* filters and a search by IP or MAC.
  - **Forget:** per device, or *Forget inactive devices*. *Inactive* means no frame in 5 minutes, or none since the restart.
- **Settings:** Wi-Fi network and password, PLC IP, setup password, *Also bridge other devices on the switch*. *Save and restart* applies them in about 5 s. Leaving a password field empty keeps the saved one.
- **Firmware update:** upload `build/wt32_eth2ap.bin`. Images from other projects are refused.

The setup network has its own MAC address and never carries PLC traffic. It opens:

- for 10 minutes after **every power-up or restart** (power-cycling the bridge is the "button"),
- when the bridge has had **no Wi-Fi for 2 minutes**,
- whenever **no Wi-Fi network is configured**,
- on the console command `setup on`.

It closes after 10 idle minutes, but only while the bridge is connected to your Wi-Fi.

### Serial console

Type commands in the serial monitor (`idf.py -p COM6 monitor`) at the `bridge>` prompt. Log lines may interleave with it.

| Command | Does |
| :-- | :-- |
| `status` | Links, PLC, counters, setup access point |
| `wifi <ssid> [password]` | Saves the Wi-Fi network (quote names with spaces) |
| `plcip <a.b.c.d \| auto>` | Saves the PLC IP |
| `nat on` / `nat off` | Bridges other IPv4 devices on the switch too (applies after `restart`) |
| `nat forget <a.b.c.d \| inactive \| all>` | Removes devices from the saved table (one address, the inactive ones, or all) |
| `setup on` / `setup off` | Opens or closes the setup access point |
| `setuppass <password>` | Saves the setup access point password |
| `restart` | Restarts and applies saved settings |
| `factory-reset` | Erases saved settings and the cached PLC MAC, then restarts |
| `help` | Lists the commands |

### Firmware updates and rollback

An uploaded image is written to the other app slot and started. It's confirmed once the bridge connects to Wi-Fi or the setup page loads. If it crashes or gets stuck before that, the next restart (at the latest the 10-minute Wi-Fi watchdog) **returns to the previous firmware** automatically. Update while you're not actively online with TIA Portal: writing flash briefly pauses the bridge.

## Mode 0: bridge's own access point

Set `CONFIG_BRIDGE_MODE_SOFTAP=y` (instead of `CONFIG_BRIDGE_MODE_STA_CLONE=y`) and the `CONFIG_EXAMPLE_WIFI_*` options.

- The **SoftAP only comes up after the Ethernet link is up**, so the PLC must be connected and powered. It shuts down again when the link drops.
- The monitor shows `Ethernet Link Up`, then `Wi-Fi AP got a station connected` when the laptop joins.
- There is **no DHCP server**: give the laptop's Wi-Fi adapter a static IP in the PLC's subnet (admin prompt; the adapter is named `WiFi` on this PC, check yours with `Get-NetAdapter`):

  ```bash
  netsh interface ipv4 set address name="WiFi" static 192.168.0.100 255.255.255.0
  ```

  Switch it back to DHCP afterwards:

  ```bash
  netsh interface ipv4 set address name="WiFi" dhcp
  ```

- TIA Portal's *Update accessible devices* lists the PLC; go online and download as usual.

## Troubleshooting

| Symptom | Likely cause |
| :-- | :-- |
| EMAC `reset timeout`, no Ethernet | The 50 MHz oscillator isn't running. Check `CONFIG_ETHERNET_EXT_OSC_EN_GPIO_NUM=16` and that *Board Specific Init* is set to *Default Init Function* |
| Board boots into download mode or boots erratically | `IO0` still tied to GND, or the supply is too weak (Wi-Fi TX peaks) |
| PHY not detected | PHY address. Try `CONFIG_ETHERNET_PHY_ADDR=-1` (auto-detect) to confirm |
| Mode A: `No Wi-Fi network configured` | `CONFIG_BRIDGE_STA_SSID` is empty |
| Mode A: waits forever at `waiting for the PLC on Ethernet` | Wi-Fi only starts once the PLC's MAC is known. `Ignoring traffic from <IP>` means the PLC has a different IP than `CONFIG_BRIDGE_PLC_IP`. `No answer from <IP>` means nothing at that address replied. Fix the IP, or leave it empty to learn it, and unplug/replug the Ethernet cable so the PLC announces itself |
| Mode A: repeated `Wi-Fi disconnected (reason …)` | **201**: network not found (wrong SSID, or 5 GHz only). **15 / 202 / 204**: usually a wrong password. **210 / 211**: security mode mismatch. Also check MAC filtering on the router. Full list: ESP-IDF `wifi_err_reason_t` |
| Mode A: connected, but no ping | PLC IP not in the router's subnet, client isolation on, or the laptop still has a static IP |
| Mode A: another device isn't reachable | Check `status` / *Other devices*: it appears once it has sent an IP or ARP frame. Its IP must be static and in the router's subnet. `"Bridge other devices" stays off until the PLC IP is set` means exactly that |
| Mode A: `Device table full: dropped …` | More devices than `CONFIG_BRIDGE_NAT_MAX_DEVICES` (8) talk on the switch. Raise it (up to 16), or forget old ones on the setup page |
| Mode A: the device list shows old devices | It's saved in flash on purpose. Use *Forget* or *Forget inactive devices* on the setup page, or `nat forget inactive` |
| Mode A: "PLC IP" set to another device's IP | The bridge then joins Wi-Fi as that device: the PLC drops to IPv4-only access, with no *Accessible devices* and no PROFINET IO to Wi-Fi. Set it to the PLC's own IP |
| Mode A: `Setup access point unavailable` / `disabled` | The setup password is shorter than 8 characters. Set one with the console: `setuppass <password>`, then `restart` |
| Mode A: setup page doesn't open | Join `WT32-Bridge-Setup` first, then open `http://192.168.4.1` (not https). Phones may need "stay connected" because the network has no internet |
| Mode A: `sdkconfig.defaults` Wi-Fi/PLC IP changes ignored | Settings saved on the bridge override the build defaults. Change them on the setup page, or run `factory-reset` |
| Mode A: firmware update "not WT32 PLC Bridge firmware" | Wrong file. Upload `build/wt32_eth2ap.bin`, not the bootloader, partition table or another project's image |
| Mode A: `eth->wifi … tx fail` keeps rising | Weak signal or a congested channel. Check `rssi` in the statistics line |
| Mode 0: SoftAP not visible | No Ethernet link: the PLC is off or the cable is unplugged. The AP only starts on link-up |
| Mode 0: laptop gets no IP | Expected: there's no DHCP. Use a static IP |
| `sdkconfig.defaults` / `sdkconfig.secrets` edits have no effect | Delete `sdkconfig` or run `idf.py fullclean` |
| Setup AP disabled or no Wi-Fi after a fresh clone | `sdkconfig.secrets` is missing: copy `sdkconfig.secrets.example`, fill it in, delete `sdkconfig`, build |
| Windows build errors like "opening dependency file … No such file or directory" | Path too long. Keep the project and build directory at short paths |
