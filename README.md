# THE N OPERATION

An offensive security toolkit built for **iSH** (Alpine Linux on iOS).
Recon → scan → web → exploit → OSINT, all from your phone.

## What it does

- **Recon** — nmap connect scans, DNS footprint, subdomain enum (crt.sh)
- **Web** — nuclei templates, nikto, whatweb, gobuster, ffuf
- **Exploit** — searchsploit, sqlmap, hydra, metasploit (remote handoff)
- **OSINT** — theHarvester, subfinder, sherlock, holehe, waybackurls

## What it cannot do

iSH has no raw sockets. These will not work:

- `nmap -sS` (SYN scan) — use `-sT`
- `nmap -O` (OS detection)
- packet crafting (scapy raw, hping3 raw)
- native metasploit payloads (use remote msfconsole)

## Install

```sh
# in iSH
apk add git bash
git clone https://github.com/<you>/nop.git ~/nop
cd ~/nop
chmod +x setup.sh nop.sh
./setup.sh
```

## Usage

```sh
~/nop/nop.sh recon   example.com
~/nop/nop.sh scan    example.com
~/nop/nop.sh web     https://example.com
~/nop/nop.sh exploit example.com
~/nop/nop.sh osint   example.com
~/nop/nop.sh full    example.com
```

Results land in `~/nop/out/<target>/` and `~/nop/logs/nop.log`.

## Menu

Running `~/nop/nop.sh` with no args opens an interactive menu.

## Legal

Use only against systems you own or have written permission to test.
The author takes no responsibility for misuse.

## License

MIT
