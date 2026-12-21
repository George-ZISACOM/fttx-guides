# ZISACOM FTTx & Optical Networking Field Guides

Practical configuration notes, hardware specs, and free engineering tools for ISPs, system integrators, and network engineers.

Official Website & Store: **[https://www.zisacom.com](https://www.zisacom.com)**  
Contact: `info@zisacom.com`

---

## Free Online Engineering Tools

- **[GPON / XGS-PON Optical Power Budget & Splitter Loss Calculator](https://www.zisacom.com/optical-power-budget-calculator)**  
  Calculate 1:2 to 1:128 PLC splitter attenuation, fiber distance loss, ITU-T Class B+/C+/C++/N1/N2 margin, and convert `dBm ↔ mW` instantly.

---

## Flagship Hardware & Documentation

| Product | Category | Key Specs | Official Page |
| :--- | :--- | :--- | :--- |
| **OP151XGS** | 10G XGS-PON SFP+ ONU Stick | MAC, 8311 Firmware Ready, SC/APC, Industrial Temp, 20km | [Specs & Store](https://www.zisacom.com/shop/122111-op151xgs-xgspon-onu-sfp-60) · [vs WAS-110 (2026)](https://www.zisacom.com/blog/isp-4/op151xgs-vs-was-110-40) |
| **GHN381** | G.hn Wave-2 SFP Stick | Gigabit Ethernet over existing 2-wire phone lines, ~1.8W | [Specs & Store](https://www.zisacom.com/shop/ghn381-g-hn-sfp-module-51) |
| **OP1601R** | Mini 1-Port GPON OLT | Fanless desktop, 10G SFP+ uplink, built-in Class C++ SFP (1:64) | [Specs & Store](https://www.zisacom.com/shop/112100-op1601r-gpon-olt-120) |
| **OP1601XGS** | Combo Mini OLT | 1-Port 10G XGS-PON & GPON Combo, 10G SFP+ uplink | [Specs & Store](https://www.zisacom.com/shop/112100-op1601xgs-xgspon-olt-138) |
| **OT30** | Handheld Mini OTDR | 1310/1550nm, 26/24dB, 100km, OPM + VFL + OLS + Event Map | [Specs & Store](https://www.zisacom.com/shop/ot30-handheld-otdr-fiber-tester-112) |

---

## Quick Deployment Notes

### 1. OP151XGS (XGS-PON ONT Bypass)
- Management Web UI (with 8311 firmware): `192.168.11.1`
- Validated routers: Ubiquiti UDM Pro / UDM SE, MikroTik CCR / CRS, Netgate / pfSense, OPNsense
- Thermal tip: Use an SFP+ heatsink + adequate switch airflow for continuous 10G operation.

### 2. GHN381 (Ethernet Over Existing 2-Wire Copper)
- Requires a **CO (Master / `vH`)** + **CPE (Remote / `vG`)** pair.
- Typical power draw: `~1.8W` per module (safe for passive-cooled MikroTik SFP cages such as L009 / CRS series).
- Transparent Layer 2 bridging (DHCP & VLAN pass-through).

### 3. Resources & Downloads
- [Technical Document Center (Datasheets & Manuals)](https://www.zisacom.com/technical-documents.html)
- [Technical Support](https://www.zisacom.com/technical-support)
