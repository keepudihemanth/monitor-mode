# monitor-mode
Monitor mode on Linux is a special mode for wireless network interfaces that allows your Wi-Fi adapter to capture all wireless packets in the air, regardless of their intended destination. This is essential for tasks like wireless packet analysis, penetration testing, and troubleshooting wireless networks. Below is an overview of what monitor mode is, how to enable it, and how to capture traffic.

---

### **What is Monitor Mode?**

- **Monitor Mode:**  
  - Allows your Wi-Fi adapter to listen to all wireless traffic on a channel, not just the packets addressed to your device.
  - Useful for packet sniffing and network analysis (e.g., with Wireshark or tcpdump).
  - Different from “promiscuous mode,” which works for wired adapters.

---

### **Requirements**

1. **Compatible Wi-Fi Adapter:**  
   - Not all adapters support monitor mode. Popular chipsets: Atheros, Ralink, Realtek (some models), Broadcom (limited).
2. **Drivers:**  
   - The correct driver must support monitor mode.

---

### **Installation Steps**

**1. Check Adapter Compatibility**
```bash
iw list
```
Look for “Supported interface modes” and “monitor”.

**2. Install Required Tools**
- **aircrack-ng** (suite for wireless auditing)
- **iw** (tool for wireless management)
- **Wireshark** (packet analysis)
```bash
sudo apt-get update
sudo apt-get install aircrack-ng iw wireshark
```

---

### **Enable Monitor Mode**

#### **Using `airmon-ng`:**
```bash
sudo airmon-ng check kill        # Kill interfering processes
sudo airmon-ng start wlan0       # Replace wlan0 with your interface name
```
This will create a new interface, usually named `wlan0mon`.

#### **Using `iw`:**
```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up
```

---

### **Capture Wireless Traffic**

#### **With tcpdump:**
```bash
sudo tcpdump -i wlan0mon -w capture.pcap
```

#### **With Wireshark:**
1. Start Wireshark.
2. Select the monitor mode interface (e.g., `wlan0mon`).
3. Start capturing.

---

### **Restoring Managed Mode**

After you're done:
```bash
sudo airmon-ng stop wlan0mon
sudo service NetworkManager restart
```
Or with `iw`:
```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type managed
sudo ip link set wlan0 up
```

---

### **Cautions**

- You may need root privileges (use `sudo`).
- Capturing traffic may be illegal without permission—follow local laws.
- Not all Wi-Fi adapters/chipsets/drivers support monitor mode.

---

**Summary:**  
Monitor mode lets you capture all wireless packets using a compatible adapter. Tools like `aircrack-ng`, `iw`, `tcpdump`, and `Wireshark` help you enable monitor mode and analyze traffic.

Let me know if you need specific instructions for your adapter or have questions about analyzing the captured traffic!
