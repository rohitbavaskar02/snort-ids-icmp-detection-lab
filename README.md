# Snort Network Intrusion Detection System (IDS)

## 📌 Project Overview

This project demonstrates the setup, configuration, and testing of **Snort**, an open-source **Network Intrusion Detection System (NIDS)**.

Snort was configured on **Ubuntu Linux** to monitor network traffic and detect suspicious activity using detection rules. The project includes Snort installation, configuration validation, IDS operation, and **ICMP ping detection**.

---

## 🎯 Objectives

* Install and configure **Snort IDS** on Ubuntu.
* Verify the Snort installation and version.
* Validate the Snort configuration and loaded rules.
* Run Snort in network monitoring mode.
* Create/test an **ICMP detection rule**.
* Detect ICMP ping traffic and generate security alerts.
* Understand the basic workflow of a **Network Intrusion Detection System**.

---

## 🛠️ Tools & Technologies

* **Snort 3.12.2.0**
* **Ubuntu Linux**
* **Linux Terminal**
* **Snort Rules**
* **ICMP**
* **Network Interface: ens33**
* **NIDS / IDS Concepts**

---

## 🔹 1. Snort Installation & Configuration

Snort was configured on the Ubuntu system with the required dependencies and installation paths.

The configuration process successfully completed and generated the required build files.

### Screenshot

![Snort Installation and Configuration](01_Snort_Installation_Configuration.png)

---

## 🔹 2. Snort Build Successfully Completed

The Snort source code was successfully compiled using the build environment.

The terminal output shows the build process reaching **100%**, with the Snort executable and related components successfully built.

### Screenshot

![Snort Build Successful](02_Snort_Build_Successful.png)

---

## 🔹 3. Snort Installation Successfully Completed

After the build process, Snort and its required documentation/components were installed successfully under the `/usr/local` directory.

### Screenshot

![Snort Installation Successful](03_Snort_Installation_Successful.png)

---

## 🔹 4. Snort Version Verification

The installed Snort version was verified using:

```bash
snort -V
```

The system successfully reported:

**Snort Version: 3.12.2.0**

This confirms that Snort was installed correctly and is available from the terminal.

### Screenshot

![Snort Version Verification](04_Snort_Version_Verification.png)

---

## 🔹 5. Snort Configuration Validation

Before starting network monitoring, the Snort configuration was validated.

The configuration check successfully loaded the Snort rules and completed with:

**Snort successfully validated the configuration (with 0 warnings).**

This confirms that the configuration and rule set were syntactically valid.

### Screenshot

![Snort Configuration Validation](05_Snort_Configuration_Validation.png)

---

## 🔹 6. Running Snort as an IDS

Snort was started in packet-monitoring mode on the network interface:

```text
ens33
```

Snort successfully started packet processing and began monitoring network traffic for configured detection rules.

### Screenshot

![Snort IDS Running](06_Snort_IDS_Runnin.png)

---

## 🔹 7. ICMP Ping Detection

An ICMP detection rule was tested by generating ICMP ping traffic.

Snort successfully detected the ICMP packets and generated alerts such as:

```text
"ICMP Ping Detected"
```

The alerts displayed the source and destination information, demonstrating that Snort was successfully identifying the configured network activity.

### Screenshot

![ICMP Alert Detection](07_Snort_ICMP_Alert_Detection.png)

---

## 📊 Project Workflow

```text
Ubuntu Linux
     ↓
Install Snort
     ↓
Build & Configure Snort
     ↓
Validate Configuration
     ↓
Start Snort IDS
     ↓
Monitor Network Traffic
     ↓
Generate ICMP Traffic
     ↓
Snort Detects ICMP Activity
     ↓
Security Alert Generated
```

---

## 🔍 Key Learning Outcomes

* Understanding the role of **Network Intrusion Detection Systems (NIDS)**.
* Installing and configuring **Snort 3** on Linux.
* Understanding Snort configuration and detection rules.
* Monitoring live network traffic.
* Detecting **ICMP-based network activity**.
* Interpreting Snort security alerts.
* Understanding the basic workflow of **SOC network monitoring**.

---

## 🛡️ SOC Analyst Relevance

This project demonstrates practical experience with a network security monitoring tool used for detecting suspicious network activity.

The project helped develop skills in:

* **Network Traffic Monitoring**
* **IDS Alert Analysis**
* **Detection Rules**
* **ICMP Traffic Analysis**
* **Linux Security Tools**
* **Security Event Investigation**
* **SOC Monitoring Fundamentals**

---

## 📁 Project Structure

```text
Snort-IDS-Project/
│
├── README.md
│
└── screenshots/
    ├── IMAGE_NAME_HERE
    ├── IMAGE_NAME_HERE
    ├── IMAGE_NAME_HERE
    ├── IMAGE_NAME_HERE
    ├── IMAGE_NAME_HERE
    ├── IMAGE_NAME_HERE
    └── IMAGE_NAME_HERE
```

---

## ✅ Result

Snort was successfully installed, configured, validated, and executed as a **Network Intrusion Detection System**.

The project successfully demonstrated the detection of **ICMP ping traffic** and the generation of corresponding security alerts.

---

## 👨‍💻 Author

**Rohit Sharad Bavaskar**

Aspiring Cybersecurity Professional
B.Tech Computer Engineering (Data Science)
