Home Lab: Detecting a Port Scan
By Sohaib

Goal

Build a small home network lab to learn networking, run an intrusion detection system, and capture and analyse a real port scan on my own devices.
Lab Setup
• Lab server: an old HP EliteBook Folio 9470m (Intel Core i5, 4 GB RAM) running Ubuntu Server, installed directly on the laptop from a bootable USB drive. Server name: homelab.
• Main laptop: an ASUS TUF Gaming A15 running Windows 11, used for Wireshark and Nmap (Zenmap).
• Phone: an Android phone running Termux with Nmap installed.
• Network: all devices on my home router, with the server on Ethernet.
• Tools: Ubuntu Server, Suricata, tcpdump, Wireshark, Nmap, Termux, OpenSSH.
All scanning was done only on my own network, against my own devices.
Steps
1.  Downloaded the Ubuntu Server ISO and Rufus on the ASUS, and made a bootable USB drive.
2.  Booted the EliteBook from the USB (UEFI native mode) and installed Ubuntu Server on the whole disk, with OpenSSH enabled.
3.  Checked the network: the server got an address by DHCP, and the phone could ping it.
4.  Installed Suricata on the server, set its network interface to the Ethernet port, and loaded the Emerging Threats rules with suricata-update. The configuration test passed.
5.  Installed Termux from F-Droid on the phone, then installed Nmap.
6.  Ran an Nmap scan against the server while capturing traffic with tcpdump on the server.
7.  Copied the capture file to the ASUS on a USB drive and opened it in Wireshark.
8.  Set up a live remote capture in Wireshark over SSH, trusted the server’s host key, and allowed tcpdump to run with sudo without a password prompt.
9.  Ran an Nmap scan from the ASUS and watched it live in Wireshark, then saved the capture.
Problems and Fixes
• Windows would not start on the EliteBook. Installed Ubuntu Server directly instead of using virtual machines, which also suits the 4 GB of RAM.
• The laptop froze at the boot menu. Changed the boot mode to UEFI native in the BIOS and booted from the USB again.
• Termux package update failed. The mirror was not set up, and it fixed itself on retry. The config file prompts were answered with N to keep the current files.
• Suricata showed no alerts. The default rules do not flag a plain Nmap scan, so I used Wireshark to prove what happened on the wire. A custom local rule is planned.
• Scans found no host and the capture had zero packets. The EliteBook had lost its network connection. Replugging the Ethernet cable and running netplan apply restored the address, and the capture then recorded over 2,600 packets.
• Wireshark SSH capture errors. Fixed the host key trust error by accepting the server’s key. Fixed the permission error by giving my user passwordless sudo for tcpdump only, using visudo.
What I Saw
In Wireshark, the scan shows up as many SYN packets from the scanning machine to different ports on the server. The server answers closed ports with RST, ACK. Nmap’s OS detection also sends unusual packets, such as a FIN, PSH and URG combination, plus ping and UDP probes that return port unreachable.
What I Learned
• How to install and configure Ubuntu Server and Suricata.
• How to read the network settings and troubleshoot a lost connection step by step.
• How a port scan looks in packets, and how to capture traffic with tcpdump and Wireshark, locally and over SSH.
• Why an IDS needs the right rules to alert, and why packet captures are useful for proving what happened.
Next Steps
• Add a custom Suricata rule that alerts on port scans.
• Add screenshots of the Wireshark scan capture and the Suricata setup.
• Try Kali Linux as a virtual machine on the ASUS.

Conclusion

This lab showed me how a port scan looks on the wire and why detection needs more than default settings. Suricata ran correctly, but the default rules did not flag a plain Nmap scan, so I used tcpdump and Wireshark to capture it and prove what happened. I also learned to troubleshoot a lost network connection step by step. Next, I plan to write my own detection, first as a custom Suricata rule and then as a small Python script that reads the logs.

