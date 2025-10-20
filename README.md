# task-1--nmap-wireshark-local-network-scan-for-open-ports
nmap+wireshark local network scan for open ports
192.168.64.128/24
ip a
sudo nmap -sS 192.168.64.128/24 
sudo nmap -sS -sV 192.168.64.128/24 -oN nmap_scan.txt
sudo nmap -sS -sV -O 192.168.64.128/24 -oN scan_results.txt
PORT    STATE  SERVICE  VERSION                  RISK
53/tcp  open   domain   dnsnasq 2.84rc2         Medium
