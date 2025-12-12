## Defender for Cloud - Azure

# File Integrity Monitoring (FIM) Baseline
File integrity monitoring (FIM), also known as change monitoring, examines operating system files, Windows registries, application software, Linux system files, and more, for changes that might indicate an attack.

This document defines critical Windows Registry keys, system files, and Linux directories to monitor for integrity changes.  
These paths are common persistence and tampering points targeted by attackers.

---

🔍 Why These Paths Matter
Windows Registry
- AppInit_DLLs / LoadAppInit_DLLs
  - Used to inject DLLs into processes. Attackers abuse this for persistence.
- Run / RunOnce / RunServicesOnce keys
  - Classic autostart locations for malware.

- Shell Folders / User Shell Folders (Startup)
  - Startup folder hijacking to launch malicious executables.

- Cryptography OID keys
  - Can be abused to register rogue cryptographic providers.

- SECURITY\POLICY\SECRETS
  - Stores sensitive secrets like cached credentials.

---

## 🪟 Windows Registry Keys

Windows Files
- system.ini / win.ini / autoexec.bat / config.sys

Legacy persistence mechanisms, still monitored for backward compatibility.
- boot.ini

Boot configuration tampering.
- explorer.exe / regedit.exe / userinit.exe


Core executables — modification indicates compromise.

| Monitored Entity Path                                                                 |
|----------------------------------------------------------------------------------------|
| HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Windows\loadappinit_dlls             |
| HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Windows\appinit_dlls                 |
| HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Windows\iconservicelib               |
| HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders\common startup   |
| HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders\startup          |
| HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders\common startup |
| HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders\startup     |
| HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run\                                    |
| HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce\                                |
| HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunServicesOnce\                        |
| HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows NT\CurrentVersion\Windows\appinit_dlls     |
| HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows NT\CurrentVersion\Windows\loadappinit_dlls |
| HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders\common startup |
| HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders\startup |
| HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders\common startup |
| HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders\startup |
| HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run\                        |
| HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\RunOnce\                    |
| HKLM\SOFTWARE\WOW6432Node\Microsoft\Cryptography\OID\                                  |
| HKLM\SOFTWARE\Microsoft\Cryptography\OID\                                              |
| HKLM\SECURITY\POLICY\SECRETS\                                                          |

---

## 🪟 Windows Files

| Monitored File Path   |
|-----------------------|
| \Windows\system.ini   |
| \Windows\win.ini      |
| \Windows\regedit.exe  |
| \Windows\explorer.exe |
| \Windows\System32\userinit.exe |
| autoexec.bat          |
| boot.ini              |
| config.sys            |

---

## 🐧 Linux Files & Directories

Linux Files
- /bin, /sbin, /usr/bin, /usr/sbin

Core system binaries — rootkits often replace these.
- /etc/crontab, /etc/cron./*

Cron jobs abused for persistence.
- /etc/.conf*

Configuration hijacking (e.g., sshd_config).
- /boot/

Kernel and bootloader tampering.
- /etc/init.d/

Startup scripts manipulated for persistence.
| Monitored File/Directory |
|---------------------------|
| /bin/login                |
| /bin/passwd               |
| /etc/crontab              |
| /etc/*.conf               |
| /usr/bin/                 |
| /usr/sbin/                |
| /bin/                     |
| /sbin/                    |
| /boot/                    |
| /usr/local/bin/           |
| /usr/local/sbin/          |
| /opt/bin/                 |
| /opt/sbin/                |
| /etc/init.d/              |
| /etc/cron.hourly/         |
| /etc/cron.daily/          |
| /etc/cron.weekly/         |
| /etc/cron.monthly/        |

---

## 📌 Notes
- **Hash-based monitoring** should be applied to files and binaries.  
- **Registry auditing** should be enabled for critical keys.  
- **Baseline comparison** is essential to detect unauthorized changes.  
- Integrate alerts with SIEM tools (e.g., Microsoft Sentinel, Splunk).  



## 📌 Category	Example Paths
| Monitored File/Directory |
|---------------------------------------------------------------------------------|
| Windows Persistence	  -->   Run, RunOnce, Startup folders, AppInit_DLLs         |
| Windows Core Files	  -->   explorer.exe, regedit.exe, userinit.exe, boot.ini   |
| Windows Secrets	      -->   HKLM\SECURITY\POLICY\SECRETS                        |
| Linux Persistence	    -->   /etc/crontab, /etc/cron.*/, /etc/init.d/            |
| Linux Core Binaries	  -->   /bin/, /sbin/, /usr/bin/, /usr/sbin/                |
| Linux Configs	        -->   /etc/*.conf, /boot/                                 |


## 🛡️ Best Practices for Monitoring
- Hash-based monitoring: Track cryptographic hashes of files/binaries for unexpected changes.
- Registry auditing: Enable auditing for modifications to critical keys.
- Baseline comparison: Establish a “known good” baseline and alert on deviations.
- Real-time alerts: Integrate with SIEM (e.g., Sentinel, Splunk) for immediate detection.
- Whitelist trusted changes: Avoid alert fatigue by excluding legitimate updates (e.g., Windows patches).
