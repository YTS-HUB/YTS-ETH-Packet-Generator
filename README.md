<div align="center">

# YTS Ethernet Traffic Generator

### Send. Measure. Verify.

**Multi-port · Multi-stream · Loss · Latency · Jitter · Pass / fail**

A multi-port, multi-stream Ethernet traffic generator and network tester for Windows and Linux.
Drive several ports at once, each with its own streams, see every stream's loss, order,
latency and jitter live — then turn the run into a pass/fail test with a report.

*Formerly the YTS ETH Packet Generator — version 2 is a new application, rebuilt from the engine up.*

<br>

[![Download v2.2.0](https://img.shields.io/badge/Download-v2.2.0-0FB89B?style=for-the-badge)](https://yts-hub.com/packet-generator.html)
[![Release notes](https://img.shields.io/badge/Release%20notes-2.2.0-6E5DF6?style=for-the-badge)](https://yts-hub.com/packet-generator-release-notes.html)
[![Data sheet](https://img.shields.io/badge/Data%20sheet-2.2.0-F7AB00?style=for-the-badge)](https://yts-hub.com/packet-generator-datasheet.html)
[![Website](https://img.shields.io/badge/Website-yts--hub.com-40D9EE?style=for-the-badge)](https://yts-hub.com/)

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20%7C%20Linux%20x86--64-0FB89B?style=flat-square)
![Protocols](https://img.shields.io/badge/protocols-34-6E5DF6?style=flat-square)
![Driver](https://img.shields.io/badge/driver-Npcap%20%7C%20libpcap-40D9EE?style=flat-square)

<br>

<img width="760" alt="YTS Ethernet Traffic Generator Run screen — sent and received rate, zero frame loss, average delay, delay variation, and per-port and per-stream counters" src="screenshot/ethgen-run.png">

<sub>The Run screen: six streams on two ports — rate, loss, delay, jitter and order, live</sub>

</div>

---

## What it is

**YTS Ethernet Traffic Generator** puts traffic on one or more Ethernet ports and measures what
comes back — per stream.

Every frame it sends carries a small tag with the stream it belongs to, a sequence number and its
transmit time. The receiving port reads the tag back, so the app can tell you not just how much
arrived, but **whether it arrived intact, in order and on time** — stream by stream, even when
several streams share one port.

Put two ports of the same computer on either side of a switch, router or firewall and you have a
one-way latency and loss tester with a single clock. No second computer, no hardware tester.

> Download, screenshots and full details:
> **https://yts-hub.com/packet-generator.html**

---

## What's new in 2.2

- **Control a server from your own computer.** Click the computer's name at the top left of the window
  and connect to a server that runs `sudo ethgen-cli serve`. All screens then show and control that
  server. See [Control a server](#control-a-server).
- **SSH tunnel built in.** The window opens the tunnel itself, opens it again if it drops, and closes it.
  It takes an SSH key or a password, and never saves the password.
- **Traffic outlives the connection.** If the connection or the login is lost, traffic on the server keeps
  running and the window connects again by itself. The run time shown is the server's own.
- **The access token is entered once** and then remembered, encrypted for your login on Windows.
- **A server keeps its ports and streams** from one start to the next. Nothing sends until you start it.
- **License agreement.** Installing now asks you to accept it. Scripts need `--accept-license`.
- **Fixes.** `sudo yts-ethgen` opens its window over SSH with X11 forwarding, and `ethgen-cli serve`
  started in an SSH login recognises the network card it is managed through.

New in 2.1: Linux, named ports, destination MAC by ARP, the whole run on one chart and fuller reports.

Every change, fix and known limit: **[release notes](https://yts-hub.com/packet-generator-release-notes.html)**.

---

## From 1.x to 2

| | 1.x ETH Packet Generator | 2.x Ethernet Traffic Generator |
|---|---|---|
| **Systems** | Windows | Windows and Linux |
| **Ports** | One adapter | Any number, each with a job: send, receive, both, or loopback |
| **Traffic** | One frame definition | Any number of streams per port, each with its own frame, size, rate and schedule |
| **Protocols** | Ethernet II, VLAN, IPv4, UDP/TCP/ICMP | 34 protocols and 30 templates, up to VXLAN, Geneve, GTP-U and MPLS |
| **Variation** | Fixed or random size | Per-field sweeps (VLAN, IPv4/IPv6 subnets, MAC and port ranges, lists), IMIX, drawn rate curves |
| **Measured** | Tx/Rx counters | Per-stream loss, reordering, duplicates, one-way latency (min → p99.9) and jitter |
| **Verdicts** | — | Pass/fail scenarios with criteria, and JSON / CSV / HTML / PDF reports |
| **Capture** | — | Capture, decode, BPF filter, pcap and pcapng |
| **Automation** | — | REST API with OpenAPI + bearer token, and a headless CLI for CI |
| **Remote control** | — | The window controls a server elsewhere, through an SSH tunnel it opens itself |
| **Installer** | ~65 MB | Windows 2.9 MB, Linux 12.6 MB, app and CLI |

---

## Highlights

|  | |
|---|---|
| 🔀 **Many ports, many streams** | Give each adapter a job and run any number of streams on it. Start or stop one stream without touching the others. |
| ⏱ **Measured, not just counted** | Loss, reordering, duplicates, one-way delay min / avg / max / p50 / p95 / p99 / p99.9 and delay variation (RFC 3393), per stream. |
| 🧬 **Frames that vary** | Count a VLAN ID up, sweep an IPv4 or IPv6 subnet, walk a MAC or port range. Cyclic patterns are built once before sending, so a varied stream runs at full speed. |
| 📈 **Rates that move** | Steady, ramp, steps, random, or a curve you draw with the mouse. Sizes fixed, random, increasing or IMIX. Send continuously, N frames, for a time, or in bursts. |
| ✓ **Pass / fail tests** | Script a run as steps, set criteria, get one verdict. A metric that was never measured reports *not evaluated* — never a pass. |
| 🔎 **Capture & decode** | Capture on any port, decode any frame layer by layer with its hex, export pcap, import pcap or pcapng. |
| 🙋 **Stand in for hosts** | Learn a gateway's MAC by ARP before sending, and answer ARP and ping on behalf of a stream's address. |
| ⌘ **Automation** | Everything the window does is one command — served over REST, and runnable headless from `ethgen-cli`. |
| 🖧 **Remote control** | Leave the server in the lab and work from your own PC. The same window controls its ports, streams, tests and captures over SSH. |

---

## Four screens, in order

| | | |
|:--:|---|---|
| **01** | **Ports** | Pick adapters and give each a job — send, receive, both, local or remote loopback. The test diagram draws itself. |
| **02** | **Traffic** | Add streams from 30 templates, then edit any header field, the payload, the size and the rate. |
| **03** | **Run** | Start everything, one port or one stream. Sent, received, loss, delay and jitter update live. |
| **04** | **Results** | Every counter for every port and stream, charted over the last minute or the whole run, and exported. |

---

## The real application

<table>
<tr>
<td width="50%"><img alt="Traffic screen — streams grouped by sending port, each with its protocol layers, frame size, rate, destination and state" src="screenshot/ethgen-traffic.png"></td>
<td width="50%"><img alt="Results screen — throughput of sent and received traffic over the last minute, with port and stream tables" src="screenshot/ethgen-results.png"></td>
</tr>
<tr>
<td align="center"><sub><b>Traffic</b> · streams grouped by port, each with its own layers, size and rate</sub></td>
<td align="center"><sub><b>Results</b> · throughput, frame rate, loss, delay or jitter over time</sub></td>
</tr>
<tr>
<td width="50%"><img alt="Stream editor — Ethernet II, 802.1Q VLAN, IPv4 and UDP layers, with the VLAN ID counting up from 100 over 8 values" src="screenshot/ethgen-editor-packet.png"></td>
<td width="50%"><img alt="Stream editor — rate in Mb/s, frame rate, send mode and a hand-drawn rate curve repeating every 20 seconds" src="screenshot/ethgen-editor-rate.png"></td>
</tr>
<tr>
<td align="center"><sub><b>Packet editor</b> · every field editable; a VLAN ID counting 100 → 107</sub></td>
<td align="center"><sub><b>Rate</b> · type it in any unit, or draw the curve</sub></td>
</tr>
<tr>
<td width="50%"><img alt="Flows screen — delivery counters, latency percentiles from min to p99.9, jitter and passing criteria for two flows" src="screenshot/ethgen-flows.png"></td>
<td width="50%"><img alt="Capture screen — captured frames and one frame decoded into Ethernet, IPv4, UDP and RTP fields with a hex dump" src="screenshot/ethgen-capture.png"></td>
</tr>
<tr>
<td align="center"><sub><b>Flows</b> · delivery and latency percentiles per flow</sub></td>
<td align="center"><sub><b>Capture</b> · decode any frame, field by field, with its bytes</sub></td>
</tr>
</table>

<div align="center">
<img width="760" alt="Pass / fail tests screen — a six-step scenario with five criteria, all passing, and export to PDF, HTML, CSV and JSON" src="screenshot/ethgen-tests.png">

<sub><b>Pass / fail</b> · start, learn, hold, stop, evaluate — five criteria, one verdict, four report formats</sub>
</div>

---

## What engineers test with it

| | |
|---|---|
| 🏷️ **VLAN & QoS** | Voice, video and data on their own VLANs and DSCP markings at once — and proof, per stream, of which class kept its latency when the link filled. |
| 📉 **Throughput & loss** | Ramp a stream through a device and find the rate at which loss starts, with IMIX or fixed sizes and the whole run on one chart. |
| 🧱 **Firewall & ACL** | Sweep a subnet, a port range or a protocol list from one stream, and see exactly which flows the policy passed and which it dropped. |
| 🧪 **Malformed frames** | Override any checksum, length or next-protocol value by hand, or paste the frame in hex — the tests vendors hope you never run. |
| ✅ **Acceptance runs** | Save the project, give it criteria, and run it the same way on every unit — from the window, a script or CI — with a report to file. |

---

## Control a server

The window you use locally can control another computer. The traffic runs on the server; only the controls
and the results travel to you.

1. On the server, run `sudo ethgen-cli serve`. It prints an access token. No desktop is needed.
2. In the application, click **This PC** at the top left. Enter the server's address and your SSH login,
   and paste the token.
3. The first time, compare the server's SSH key with the one shown, then trust it.

<table>
<tr>
<td width="50%"><img alt="Control another computer panel — server address, SSH login and password, the command that starts the server, and the field for its access token" src="screenshot/ethgen-remote-connect.png"></td>
<td width="50%"><img alt="Run screen of a controlled server — three streams at 225 Mbps with no loss, average delay, delay variation and the server's own run time" src="screenshot/ethgen-remote-run.png"></td>
</tr>
<tr>
<td align="center"><sub><b>Connect</b> · the server's address, your SSH login and the token it printed</sub></td>
<td align="center"><sub><b>Live results</b> · rate, loss, delay and order from the server</sub></td>
</tr>
</table>

Install 2.2.0 on both computers. The tunnel needs the `ssh` program on your own computer, which Windows 10
and 11 normally have. More, including servers that run Windows:
**[remote control on the product page](https://yts-hub.com/packet-generator.html#remote)**.

---

## Automation

The window, the REST server and the command-line runner are peer clients of the same command set,
so anything you can click, a script can do. `ethgen-cli` is installed next to the app on Windows, and
with both setups on Linux, where it needs `sudo`.

```text
ethgen-cli serve --port 8422                        REST API on 127.0.0.1, prints a bearer token
ethgen-cli run project.json --report out.html      run a saved project headless
ethgen-cli info                                     adapters, capture library and rate ceiling
```

`ethgen-cli run` exits **0** on pass, **1** on fail and **2** on error. A run that measured nothing
exits 2, never 0 — a broken rig fails the pipeline loudly instead of passing it quietly.

```bash
curl -s http://127.0.0.1:8422/v1/command \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/json' \
  -d '{"command":"query_stats"}'
```

The schema is served unauthenticated at `/v1/openapi.json`. The REST API is not encrypted: use an
SSH tunnel, or a trusted management network only.

---

## Install on Linux

```bash
tar xf yts-ethgen-2.2.0-linux.tar
sudo sh ./yts-ethgen-2.2.0-linux.run
```

The installer detects the system, installs the right package and adds missing libraries. It asks for
**Server** (command line and REST API only) or **Desktop** (with the window), and shows the license
agreement to accept. `--check` says what would be installed and changes nothing; `--uninstall` removes
the program.

To install from a script, read the agreement first (`--license` shows it), then:

```bash
sudo sh ./yts-ethgen-2.2.0-linux.run --server --accept-license
```

| System | Server setup | Desktop setup |
|---|:--:|:--:|
| Ubuntu 22.04 and newer | Yes | Yes |
| Debian 12 and newer | Yes | Yes |
| Fedora | Yes | Yes |
| Rocky / AlmaLinux / Red Hat 10 | Yes | Needs EPEL |
| Rocky / AlmaLinux / Red Hat 9 | Yes | No |

Tested on Ubuntu under WSL: the server setup of 2.2.0 on 22.04, the desktop setup of 2.1.0 on 26.04. The
others are expected to work from the versions of their libraries and have not been tried.

```text
sudo yts-ethgen                    open the window (desktop setup)
sudo ethgen-cli info               list the network cards
sudo ethgen-cli run project.json   run a saved project
sudo ethgen-cli serve              let another computer control it
```

---

## Full feature list

<details>
<summary><b>Ports</b></summary>

Several adapters at once · a job per port: send, receive or both · local loopback (no cable, nothing
on the wire) · remote loopback (reflector) · check wiring before a run · receive only what is
addressed to the port · jumbo-frame setting from the driver's list · link down / up · adapter
capability and rate-ceiling probe
</details>

<details>
<summary><b>Streams & packet editor</b></summary>

Any number of streams per port · start, stop, duplicate or switch off one stream · 30 templates ·
add, remove and reorder layers · every field editable down to the bit · computed lengths,
checksums and next-protocol values, overridable by hand · per-field count up/down, range, list,
IPv4/IPv6 subnet, MAC range, port range, random · flow sets (several fields varied together) ·
payload as zeros, pattern, counting bytes, text, random or exact bytes · hex dump copy and paste ·
addresses taken from the ports · learn destination MAC by ARP · answer ARP and ping per stream
</details>

<details>
<summary><b>Protocols (34)</b></summary>

**Layer 2:** Ethernet II · 802.3 · LLC · SNAP · 802.1Q VLAN · QinQ · MPLS · PPPoE · ARP · LLDP ·
LACP · STP · 802.3x PAUSE · PTPv2<br>
**Layers 3 & 4:** IPv4 · IPv6 · ICMPv4 · ICMPv6 · IGMPv3 · OSPFv2 · GRE · UDP · TCP · SCTP<br>
**Tunnels & applications:** VXLAN · Geneve · GTP-U · DNS · DHCP · NTP · RTP · BFD · HTTP · syslog ·
raw bytes
</details>

<details>
<summary><b>Sizes & rates</b></summary>

Fixed, random range, increasing or IMIX frame sizes (presets 64–9000) · rate as % of line,
frames/s, bps, kb/s, Mb/s or Gb/s · rate counted on the wire, by frame or by payload · steady,
ramp, steps, random or hand-drawn rate over time, repeating · send continuously, a number of
frames, for a time, or in bursts · edits reach a stream that is already running
</details>

<details>
<summary><b>Measurement</b></summary>

Per-stream tag (stream id, sequence, optional transmit timestamp) · loss and loss % · reordering ·
duplicates · one-way delay min / avg / max · p50 / p95 / p99 / p99.9 on flows · delay variation
(RFC 3393) · per-port and per-stream counters · live charts over the last minute or the whole run ·
clear statistics without restarting traffic · export results as PDF, HTML, CSV or JSON
</details>

<details>
<summary><b>Flows, tests & reports</b></summary>

Flows (streams from one port, received on another) · standard criteria in one click · scenarios
as steps: start flows, wait, change a rate, stop, evaluate · criteria on received frames, loss,
throughput of target, rate error, reordering, duplicates, sequence gaps, latency
percentiles and jitter · PASS / FAIL / NOT EVALUATED · JSON, CSV, HTML and A4 PDF reports
</details>

<details>
<summary><b>Capture</b></summary>

Capture on any port · BPF filter · scroll through every frame held · list filter · layer-by-layer
decode with hex · conversations · export pcap · import pcap and pcapng
</details>

<details>
<summary><b>Automation, remote control & application</b></summary>

REST API with OpenAPI schema and bearer-token auth, bound to 127.0.0.1 by default · headless
`ethgen-cli` with CI-friendly exit codes · control a server that runs `ethgen-cli serve` from the window,
through a built-in SSH tunnel or directly · projects saved as one file (1.x configurations migrated)
· keeps the PC and display awake while traffic runs · update check at start
</details>

---

## Technical specifications

| | |
|---|---|
| **Windows** | Windows 10 / 11 (64-bit) |
| **Linux** | x86-64, glibc 2.34 or newer · kernel 5.9 or newer for AF_XDP |
| **Driver** | Windows: [Npcap](https://npcap.com/) — the installer finds it, or offers to download it from npcap.com · Linux: libpcap, AF_PACKET or AF_XDP |
| **Rights** | Administrator (Windows) or `sudo` (Linux) |
| **Adapters** | Any wired Ethernet adapter Npcap (Windows) or the system (Linux) can open; one or more |
| **Protocols** | 34, from Ethernet II to VXLAN and GTP-U · 30 templates |
| **Measured** | Per stream: loss, reordering, duplicates, one-way latency (min → p99.9), jitter |
| **Rate ceiling** | Windows: ~236,000 frames/s per adapter (Npcap's send path) · 1 GbE line rate from ~600-byte frames |
| **Automation** | REST + OpenAPI, bearer token · `ethgen-cli` · JSON, CSV, HTML, PDF reports |
| **Remote control** | Window on Windows or Linux → server running `ethgen-cli serve`, through an SSH tunnel · same version on both |
| **Installer** | Windows: 2.9 MB, zipped setup · Linux: 12.6 MB, one `.tar` for all supported systems · both include the app, `yts-ethgen`, and `ethgen-cli` · not digitally signed |
| **Licence** | Currently free for personal and commercial use |

---

## Download

<div align="center">

### [⬇ Get the Ethernet Traffic Generator v2.2.0](https://yts-hub.com/packet-generator.html)

**Windows 10 / 11 (64-bit) · Linux x86-64**

**[Product page](https://yts-hub.com/packet-generator.html)** ·
**[Data sheet](https://yts-hub.com/packet-generator-datasheet.html)** ·
**[Latest release on GitHub](https://github.com/YTS-HUB/YTS-Ethernet-Traffic-Generator/releases/latest)**

The same files are on the product page and in the GitHub release, which also lists their SHA-256.

</div>

---

## Responsible use

This tool transmits traffic on a live network. **Use it only on infrastructure you own or have
written permission to test.** Generated traffic can saturate links, trip storm-control, and will
look like an attack to anything monitoring the segment — run it on a lab link or in an agreed
maintenance window. Local loopback lets you check a whole setup without putting a single frame on
the wire.

---

## FAQ

<details>
<summary><b>What changed from the ETH Packet Generator 1.x?</b></summary>

Version 2.0 is a new application with a new name. The 1.x packet generator sent frames from one
adapter and counted them. 2.0 drives several ports at once, each with any number of independently
paced streams, and measures every stream on its own: loss, reordering, duplicates, one-way latency
and jitter. It adds pass/fail tests with reports, packet capture and a REST API. See the
[release notes](https://yts-hub.com/packet-generator-release-notes.html).
</details>

<details>
<summary><b>How does it measure loss and latency per stream?</b></summary>

Every frame carries a small tag in its payload with the stream it belongs to, a sequence number
and, optionally, its transmit time. The receiving port reads the tag back, so loss, reordering,
duplicates and delay are counted for each stream separately, even when several streams share one
port.
</details>

<details>
<summary><b>How fast can it send?</b></summary>

On Windows the limit is Npcap's send path: about 236,000 frames per second per adapter. That is
1 Gbit/s line rate from frames of about 600 bytes upward; smaller frames are limited by frame rate.
On Linux it sends through AF_XDP or AF_PACKET; those rates are estimates so far, not measurements on
a network card, and the [data sheet](https://yts-hub.com/packet-generator-datasheet.html) marks them as such.
The Capability screen shows the figure for your adapter and says in advance whether a rate you ask
for will fit.
</details>

<details>
<summary><b>Do I need a second computer or a hardware tester?</b></summary>

No. Put two ports of the same computer on either side of the device under test and it measures one-way
latency with one clock. Local loopback checks a setup with no cable at all, and remote loopback
turns a port into a reflector.
</details>

<details>
<summary><b>Can I control a server from my own PC?</b></summary>

Yes, since version 2.2. Run `ethgen-cli serve` on the server and connect to it from the window on your own
PC, on Windows or Linux. The application opens the SSH tunnel itself. The ports and the traffic are the
server's, and traffic there keeps running if the connection is lost. Install the same version on both
computers. See [Control a server](#control-a-server).
</details>

<details>
<summary><b>Does it work on Wi-Fi adapters?</b></summary>

It is built for wired Ethernet. Wireless adapters and their drivers may rewrite or refuse raw
frames, so results over Wi-Fi are not representative.
</details>

<details>
<summary><b>What does it need to run?</b></summary>

On Windows: Windows 10 or 11, 64-bit, Npcap and administrator rights. The installer finds Npcap or
offers to download it from npcap.com. On Linux: an x86-64 processor, glibc 2.34 or newer, libpcap and
administrator rights (`sudo`); AF_XDP needs kernel 5.9 or newer. See
[Install on Linux](#install-on-linux) for the supported systems.
</details>

<details>
<summary><b>Is the source code here?</b></summary>

No — this repository is the public home for documentation, screenshots and issue reports. The
application itself is closed source, distributed from
[yts-hub.com](https://yts-hub.com/packet-generator.html) and in this repository's
[releases](https://github.com/YTS-HUB/YTS-Ethernet-Traffic-Generator/releases/latest).
</details>

---

## More from YTS-Hub

| | |
|---|---|
| 🖥 **[YTS Terminal Manager](https://yts-hub.com/terminal-manager.html)** | SSH, Telnet, Serial, SFTP, FTP, SCP and RDP in one app — with a built-in AI assistant, Python automation and an embedded server stack. |
| 🔌 **[Serial Traffic Generator](https://yts-hub.com/serial-generator.html)** | Stress-test RS-232/RS-485 links with patterns, error injection and a visual comparator. |

---

<div align="center">

**[yts-hub.com](https://yts-hub.com/)** · *Master the Network*

Professional network tools. Built by an engineer, for engineers.

Questions or bugs? [Open an issue](../../issues) or use the
[contact page](https://yts-hub.com/contact.html).

</div>
