# Mini-Project-Key-Logger
This project is a beginner-level programming and cybersecurity learning project developed as part of my training journey. It combines the programming concepts I have learned with AI-assisted development to better understand how keyboard input monitoring works from a technical perspective.  



# 🛡️ Sentinel Keylogger Detector

Sentinel Keylogger Detector is a Windows security tool built with Python that helps identify processes and system activities that may be related to keyloggers. Rather than depending only on antivirus signatures, it looks for suspicious behavior by examining running processes, startup programs, and active network connections.

The goal of this project is to demonstrate how heuristic analysis can be used to detect potentially malicious activity without making any changes to the system. Everything is performed in a read-only manner, making it safe to use for learning and basic security assessments.

---

## 🚀 Features

- Scan running processes for suspicious behavior
- Check startup entries for possible persistence mechanisms
- Monitor active network connections
- Assign a heuristic-based risk score to suspicious processes
- Optional VirusTotal hash lookup for additional reputation checks
- Generate detailed PDF security reports
- Clean and modern GUI built with CustomTkinter
- Logging and configuration support
- Read-only analysis with no system modifications

---

## 📂 Project Structure

```text
Sentinel-Keylogger-Detector/
│
├── gui/
│   ├── Dashboard
│   ├── Process Scanner
│   ├── Startup Scanner
│   ├── Network Scanner
│   └── Report Viewer
│
├── scanners/
│   ├── Process Scanner
│   ├── Startup Scanner
│   ├── Network Scanner
│   ├── Heuristic Engine
│   └── VirusTotal Integration
│
├── reports/
│   └── PDF Report Generator
│
├── utils/
│   ├── Configuration
│   └── Logging
│
├── assets/
├── main.py
└── requirements.txt
```

---

## ⚙️ Technologies

- Python 3.11+
- CustomTkinter
- psutil
- Windows System APIs
- VirusTotal API
- ReportLab

---

## 🎯 How It Works

The application gathers information from different parts of the operating system and analyzes it for suspicious patterns.

The scanning process includes:

1. Collecting information about running processes.
2. Checking startup locations for programs that automatically launch.
3. Reviewing active network connections.
4. Applying heuristic rules to identify unusual behavior.
5. Optionally verifying file hashes with VirusTotal.
6. Calculating a risk score based on the collected indicators.
7. Generating a PDF report with the scan results.

---

## 📊 Detection Indicators

The detector looks for several common warning signs, including:

- Suspicious process names
- Executables running from unusual locations
- Unsigned applications (when available)
- Suspicious startup persistence
- Unexpected outbound network activity
- Multiple indicators that together increase the overall risk score

> **Note:** A high risk score does **not** automatically mean a process is malicious. It simply suggests that the process deserves closer inspection.

---

## 🖥️ Requirements

- Windows 10 or Windows 11
- Python 3.11 or later
- Packages listed in `requirements.txt`

---

## ▶️ Installation

```bash
git clone https://github.com/yourusername/Sentinel-Keylogger-Detector.git

cd Sentinel-Keylogger-Detector

pip install -r requirements.txt

python main.py
```

---

## 📚 Educational Purpose

This project was developed as a learning resource for students and cybersecurity enthusiasts who want to understand how behavioral detection works. It demonstrates techniques commonly used by security analysts to investigate suspicious system activity without interacting directly with malware.

---

## ⚠️ Disclaimer

Sentinel Keylogger Detector is intended for **educational and defensive cybersecurity purposes only**. The application performs read-only analysis and does not capture keystrokes, modify the operating system, terminate processes, or bypass security protections. Its findings are based on heuristic analysis and should always be verified through additional investigation.

---

## 📌 GitHub Description

**A Python-based Windows security tool that detects potential keylogger activity through heuristic analysis of processes, startup entries, and network connections with PDF reporting and optional VirusTotal integration.**
