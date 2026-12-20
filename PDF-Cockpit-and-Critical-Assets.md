# A4 PDF Cockpit & Critical Assets Focus (v5.1)

Starting with **v5.1.0**, `lnms-repport-plugin` generates standalone, paginated **A4 PDF reports** alongside visual Web snapshots using pure PHP (`dompdf/dompdf` + native SVG vector charts).

## 1. Multi-Page A4 PDF Structure

1. **Page 1 — Executive Cockpit (15-second overview)**
   - **5-KPI Strip**: Fleet Status & SLA, Cumulative Top-10 Electrical Power (kW), Saturated/Error Links, Core Routing (`BGP` / `OSPF`), and System/SAN Alerts with snapshot delta (`Δ`).
   - **Priority Attention Callout**: Highlights `DOWN` devices, UPS battery failures, critical SAN/hardware state sensors, and `<24h` reboots.
   - **Vector Donuts & Horizontal Bar Charts**: Electrical Power breakdown (Watts/kW), Active Anomalies distribution by domain, Top Electrical Consumers (UPS vs PDU), and UPS Load Capacity (%).
2. **Page 2 — Critical Assets Focus (VIP Devices)**
   - Dedicated cards for your most important infrastructure assets right after the executive summary.
3. **Pages 3+ — Technical Details, RRD Charts & Frequency-Aware SLA**
   - Inline visual progress gauges for Inbound/Outbound interface saturation, storage pools, CPU, memory, and 90-day SLA.
   - `Daily` reports condense SLA tables to degraded devices (`< 99.85%` or `DOWN`), while `Weekly`, `Monthly`, and `Quarterly` profiles include the full Type/OS breakdown.

## 2. Critical Assets Auto-Profiling

In **Edit Task -> Critical Assets Focus — VIP Devices**, search and add any monitored LibreNMS device. With **Auto-Detect** enabled, the plugin inspects `type`, `os`, and active RRD tables (`device_graphs`, `sensors`, `wireless_sensors`) to attach tailored SQL metrics and up to 4 RRD graphs:

| Profile | Typical OS / Devices | Tailored SQL Metrics | Default Priority RRD Graphs |
| :--- | :--- | :--- | :--- |
| **Firewall** | `panos`, `fortigate`, `asa`, `pfsense` | SLA 90d, CPU avg/max, RAM, Active Links, Peak Link, BGP/HA Health | `device_panos_sessions` / `device_fortigate_sessions`, `device_bits`, `device_processor` |
| **Core Network** | `iosxe`, `ios`, `junos`, `nxos`, `dnos` | SLA 90d, Ports UP, Sat `>=80%` & Errors, Hottest Port, BGP/OSPF, CPU/RAM | `device_bits`, `device_processor`, `device_temperature`, `device_dbm` |
| **Wireless** | `ciscowlc`, `arubaos`, `unifi` | SLA 90d, Managed APs, Active Clients, Uplink Traffic, CPU, RAM | `device_wireless_ap-count`, `device_wireless_clients`, `device_bits` |
| **Storage SAN** | `dell-compellent`, `equallogic`, `netapp`, `synology` | SLA 90d, Total/Crit Volumes, Fullest Pool, SAN Throughput, Disk/Repl. State | `device_storage`, `device_bits`, `device_processor` |
| **Power / UPS** | `apc`, `generex-ups`, `eatonups` | SLA 90d, Power Draw (W/kW), Output Load %, Runtime/Charge, Input V, Alarms | `device_power`, `device_load`, `device_runtime`, `device_voltage` |
| **Server** | `linux`, `windows`, `vmware` | SLA 90d, CPU avg/max, RAM/Swap, Fullest Disk, Traffic, Monitored Apps | `device_processor`, `device_mempool`, `device_storage`, `device_bits` |

## 3. Email Delivery Formats & Anti-Gmail Clipping

- **A4 PDF Attachment + Executive Summary (`pdf`, default)**: Lightweight executive KPI & VIP status card in email body + full A4 PDF attached.
- **A4 PDF Attachment + Full Inline HTML (`pdf_html`)**: Attaches the A4 PDF while keeping the inline CID HTML email body.
- **Inline HTML Only (`html`)**: Legacy HTML-only email mode.
- **Date in Subject**: Appends `— YYYY-MM-DD` to the email subject so Gmail treats each daily report as a distinct message without clipping sections.

## Screenshots

### Web Interface — Task Editor & Report Center

| Task Editor & Critical Assets Focus (VIP Devices) | Report Center (Dual HTML + A4 PDF Archives) |
| :---: | :---: |
| ![Task Editor & Critical Assets Focus](https://raw.githubusercontent.com/skollrc/lnms-repport-plugin/main/docs/screenshots/01-web-task-editor-critical-assets.jpg) | ![Report Center & Cockpit Preview](https://raw.githubusercontent.com/skollrc/lnms-repport-plugin/main/docs/screenshots/02-web-report-center-preview.jpg) |

### Generated A4 PDF Report — Executive Cockpit & Critical Assets

| Page 1 — Executive Cockpit, SVG Donuts & Power Bars | Page 2 — Auto-Profiled Critical Assets & RRD Graphs |
| :---: | :---: |
| ![A4 PDF Page 1 Executive Cockpit](https://raw.githubusercontent.com/skollrc/lnms-repport-plugin/main/docs/screenshots/03-pdf-page1-executive-cockpit.jpg) | ![A4 PDF Page 2 Critical Assets Focus](https://raw.githubusercontent.com/skollrc/lnms-repport-plugin/main/docs/screenshots/04-pdf-page2-critical-assets-focus.jpg) |
