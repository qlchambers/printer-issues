# Printer Not Working — Troubleshooting Guide

**A simple, practical guide** to diagnose and fix printer issues like “offline” errors, stuck print jobs, driver problems, or printers not responding.  
Tested on both USB and network printers in a lab environment.  

---

## 🚩 What This Guide Is For
**Goal:** Help you identify why a printer isn’t printing or appearing correctly on Windows.  
**Target audience:** Anyone learning IT support, helpdesk troubleshooting, or general desktop support.<br>
**Estimated time:** 15–45 minutes (depending on the exact issue)

---

## 📋 Common Symptoms
- Printer shows as “Offline” or “Unavailable”  
- Nothing prints, but jobs appear in the queue  
- Print spooler keeps stopping  
- Windows can’t find the printer  
- Prints come out blank or with weird symbols  
- Printer suddenly disconnects from Wi-Fi or network

---

## 🛠 Prerequisites
- Access to **Control Panel** or **Settings > Bluetooth & Devices > Printers & Scanners**  
- Administrator rights  
- If network printer: access to router or printer’s IP address  
- Optional: latest printer driver from manufacturer’s website

---

## 🔍 Quick Checklist
1. Is the printer powered on and showing no error lights?  
2. Are you connected via USB, Wi-Fi, or Ethernet?  
3. Can you print from another device?  
4. Has the printer been recently moved, renamed, or reinstalled?  
5. Is the print spooler service running?

---

## ✅ Fix Steps (Do these in order)

### 1 — Check Hardware & Connection
- Make sure the printer is **on** and all cables are firmly connected.  
- For network printers, print a **Network Configuration Page** from the printer menu — check the IP.  
- If Wi-Fi, make sure it’s connected to the same network as your PC.  

---

### 2 — Restart the Print Spooler
Open **Command Prompt (Admin)** and run:

```bash
net stop spooler
net start spooler
