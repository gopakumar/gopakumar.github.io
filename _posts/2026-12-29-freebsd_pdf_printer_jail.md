---
title: "Network PDF Printer in a FreeBSD Jail (AirPrint to NAS)"
header:
  overlay_image: /assets/images/print.jpg
  overlay_filter: rgba(140,140,140, .6)
  caption: "Photo credit: [**PEXELS**](https://pexels.com)"
categories:
  - FreeBSD
  - Networking
tags:
  - FreeBSD
  - Jails
  - CUPS
  - AirPrint
  - NFS
toc: true
toc_sticky: true
---

## Overview

This post sets up a virtual printer called **Save to NAS**. Pick it from the print menu on an iPhone or a Mac, and the document is saved as a PDF on the NAS.

I did this on Ubuntu a few years ago ([Install a Virtual PDF Airplay Printer]({% post_url 2020-12-30-AirplayPDF %})). This time it runs in a FreeBSD thin jail.

| Part | Where it runs | Job |
|------|---------------|-----|
| CUPS + cups-pdf | `pdfprinter` jail | Receives the print job and makes the PDF |
| `pdf-to-nas` script | `pdfprinter` jail | Copies the PDF to the NAS |
| NFS mount | FreeBSD host | Connects to the NAS |
| Avahi | FreeBSD host | Announces the printer to phones and computers |

### Values used in this post

Change these to match your network:

| What | Value |
|------|-------|
| Jail IP | `192.168.1.241` |
| Network interface | `dwc0` |
| NAS folder (UniFi NAS) | `192.168.1.60:/var/nfs/shared/allshare/pdfs` |
| Jail base | `14.2-RELEASE` thin jail using nullfs |

Run the host commands as root. The commands work in both `csh` and `sh`. Where a step shows a file, create it with an editor such as `ee`.

---

## 1. Mount the NAS on the host

```bash
sysrc nfs_client_enable=YES
service nfsclient start
mkdir -p /mnt/nas-pdfs
mount -t nfs -o rw,nfsv3 192.168.1.60:/var/nfs/shared/allshare/pdfs /mnt/nas-pdfs
touch /mnt/nas-pdfs/.nas-ok
```

The copy script looks for `.nas-ok` to confirm that the NAS is really mounted, so don't delete it.

Add this line to `/etc/fstab` to mount the folder at boot:

```fstab
192.168.1.60:/var/nfs/shared/allshare/pdfs  /mnt/nas-pdfs  nfs  rw,nfsv3,bg  0  0
```

---

## 2. Create the jail

Create the folders from the thin jail skeleton:

```bash
mkdir -p /usr/local/jails/pdfprinter-nullfs-base
cp -a /usr/local/jails/templates/14.2-RELEASE-skeleton /usr/local/jails/containers/pdfprinter
mkdir -p /usr/local/jails/containers/pdfprinter/pdfs
```

Create `/usr/local/jails/pdfprinter-nullfs-base.fstab`. The NAS line goes last, because it mounts inside the folder from the second line:

```fstab
/usr/local/jails/templates/14.2-RELEASE-base  /usr/local/jails/pdfprinter-nullfs-base/  nullfs  ro  0  0
/usr/local/jails/containers/pdfprinter  /usr/local/jails/pdfprinter-nullfs-base/skeleton  nullfs  rw  0  0
/mnt/nas-pdfs  /usr/local/jails/pdfprinter-nullfs-base/skeleton/pdfs  nullfs  rw  0  0
```

Add the jail to `/etc/jail.conf`:

```
pdfprinter {
  # STARTUP/LOGGING
  exec.start = "/bin/sh /etc/rc";
  exec.stop = "/bin/sh /etc/rc.shutdown";
  exec.consolelog = "/var/log/jail_console_pdfprinter.log";

  # PERMISSIONS
  allow.raw_sockets;
  exec.clean;
  mount.devfs;

  # HOSTNAME/PATH
  host.hostname = "pdfprinter.local";
  path = "/usr/local/jails/pdfprinter-nullfs-base";

  # NETWORK
  ip4.addr = 192.168.1.241;
  interface = dwc0;

  # MOUNT
  mount.fstab = "/usr/local/jails/pdfprinter-nullfs-base.fstab";
}
```

If you list your jails in `jail_list`, add the new one:

```bash
sysrc jail_list+=" pdfprinter"
```

Start the jail and check that it can see the NAS:

```bash
service jail start pdfprinter
jexec pdfprinter ls -a /skeleton/pdfs
```

You should see `.nas-ok`.

---

## 3. Install CUPS in the jail

```bash
jexec pdfprinter csh
```

Everything from here to the end of step 6 runs inside the jail:

```bash
pkg install cups cups-filters cups-pdf
rehash
pw useradd pdfuser -d /nonexistent -s /usr/sbin/nologin
sysrc cupsd_enable=YES
install -d -o pdfuser -m 755 /var/spool/pdfqueue
```

`rehash` is only needed in `csh`. It finds newly installed commands.

---

## 4. Add the copy script

cups-pdf runs as root and tries to set file ownership, which an NFS share that maps every user to one account can block. So the PDF is created inside the jail first, and a small script copies it to the NAS.

Create `/usr/local/bin/pdf-to-nas`:

```sh
#!/bin/sh
PATH=/bin:/usr/bin; umask 002
QUEUE=/var/spool/pdfqueue
NAS=/skeleton/pdfs

# NAS not mounted: keep the PDFs here and retry on the next print
[ -f "$NAS/.nas-ok" ] || exit 0

for f in "$QUEUE"/*.pdf; do
  [ -f "$f" ] || continue
  name=$(basename "$f")
  cat "$f" > "$NAS/.$name.part" && mv "$NAS/.$name.part" "$NAS/$name" && rm "$f"
done
```

```bash
chmod 755 /usr/local/bin/pdf-to-nas
su -m pdfuser -c 'touch /skeleton/pdfs/test'
rm /skeleton/pdfs/test
```

No error from `touch` means the jail's user can write to the NAS. The PDF is deleted from the jail only after it has been copied.

---

## 5. Configure cups-pdf

In `/usr/local/etc/cups/cups-pdf.conf`, comment out any existing lines for these settings, then add:

```
Out /var/spool/pdfqueue
AnonDirName /var/spool/pdfqueue
AnonUser pdfuser
AnonUMask 0022
Label 2
TitlePref 1
PostProcessing /usr/local/bin/pdf-to-nas
```

`Label 2` adds the job number to the file name, such as `Safari-job_4.pdf`, so two prints with the same title don't overwrite each other.

---

## 6. Create the printer

```bash
service cupsd start
cupsctl --share-printers
cupsctl 'ServerAlias=*' BrowseLocalProtocols=none
lpadmin -p PDF -D 'Save to NAS' -E -v cups-pdf:/ -m CUPS-PDF_noopt.ppd -o printer-is-shared=true
```

Now allow your home network. My devices are on both `192.168.1.x` and `192.168.2.x`, and `192.168.0.0/22` covers `192.168.0.x` to `192.168.3.x`:

```bash
sed -i '' 's/@LOCAL/192.168.0.0\/22/g' /usr/local/etc/cups/cupsd.conf
service cupsd restart
```

The first `Location` block in `/usr/local/etc/cups/cupsd.conf` should look like this:

```
<Location />
  Order allow,deny
  Allow 192.168.0.0/22
</Location>
```

Run `sed` after `cupsctl`, because `cupsctl --share-printers` can put `@LOCAL` back.

Print a test page:

```bash
/usr/local/bin/lp -U phone -d PDF /usr/local/share/cups/data/default-testpage.pdf
ls -la /skeleton/pdfs
```

Give it a few seconds, and the PDF should be on the NAS. Type `exit` to leave the jail.

---

## 7. Announce the printer with Avahi

Avahi runs on the **host**, not in the jail. This jail shares the host's network, and mDNS discovery is unreliable in that kind of jail.

First check that nothing else is using the mDNS port:

```bash
sockstat -l -p 5353
```

If nothing is listed, install Avahi:

```bash
pkg install avahi-app dbus
rehash
sysrc dbus_enable=YES avahi_daemon_enable=YES
echo '192.168.1.241 pdfprinter.local' >> /usr/local/etc/avahi/hosts
```

Set these in `/usr/local/etc/avahi/avahi-daemon.conf`, each in its existing section. Don't put comments on the same line:

```ini
[server]
use-ipv6=no
allow-interfaces=dwc0

[publish]
publish-addresses=no
```

`publish-addresses=no` stops Avahi from claiming the jail's IP for the host.

Avahi may also come with `ssh.service` and `sftp-ssh.service`, which advertise SSH on the network. They aren't needed here, and removing them doesn't affect SSH itself:

```bash
rm -f /usr/local/etc/avahi/services/ssh.service /usr/local/etc/avahi/services/sftp-ssh.service
```

Create `/usr/local/etc/avahi/services/pdf.service`:

```xml
<?xml version="1.0" standalone="no"?>
<!DOCTYPE service-group SYSTEM "avahi-service.dtd">
<service-group>
  <name>Save to NAS</name>
  <service>
    <type>_ipp._tcp</type>
    <subtype>_universal._sub._ipp._tcp</subtype>
    <host-name>pdfprinter.local</host-name>
    <port>631</port>
    <txt-record>txtvers=1</txt-record>
    <txt-record>qtotal=1</txt-record>
    <txt-record>rp=printers/PDF</txt-record>
    <txt-record>ty=Save to NAS</txt-record>
    <txt-record>pdl=application/pdf,image/jpeg,image/urf</txt-record>
    <txt-record>URF=W8,SRGB24,CP1,RS300</txt-record>
    <txt-record>Color=T</txt-record>
  </service>
</service-group>
```

The `_universal` subtype and the `URF` record are what make iPhones and iPads list it as an AirPrint printer.

Start it and check:

```bash
service dbus start
service avahi-daemon start
avahi-browse -rt _ipp._tcp
```

```
=   dwc0 IPv4 Save to NAS                                   _ipp._tcp            local
   hostname = [pdfprinter.local]
   address = [192.168.1.241]
   port = [631]
```

---

## 8. Print

- **iPhone or iPad:** Share → Print → **Save to NAS**
- **Mac:** System Settings → Printers & Scanners → Add Printer
- **Windows:** add a printer by address: `http://192.168.1.241:631/printers/PDF`

---

## Troubleshooting

These are the problems I hit along the way.

### 1. Issue: "jail already running?" for a new jail

```bash
# service jail start pdfprinter
jail already running?  (pid=1277).
```

`jls` showed that the jail wasn't running. The PID belongs to some other process that the script mistakes for this jail.

FIX: skip that check:

```bash
service jail faststart pdfprinter
```

### 2. Issue: pkg fails with "Certificate verification failed"

```bash
Certificate verification failed for /C=US/O=Internet Security Research Group/CN=ISRG Root X2
```

The jail can't find its certificates in `/etc/ssl/certs`. My [thin jail troubleshooting post]({% post_url 2025-09-21-freeebsd_jails %}) covers the same area.

FIX: rebuild the links inside the jail:

```bash
certctl rehash
```

If that doesn't help, copy the real files from the host:

```bash
mv /usr/local/jails/containers/pdfprinter/etc/ssl/certs /usr/local/jails/containers/pdfprinter/etc/ssl/certs.old
cp -RL /etc/ssl/certs /usr/local/jails/containers/pdfprinter/etc/ssl/certs
```

### 3. Issue: pkg says "Newer FreeBSD version for package"

The packages were built on 14.4 and the jail runs 14.2. Answering `y` worked here. The proper fix is to upgrade the host and the jail template to a supported release.

### 4. Issue: "lpr: PDF: unknown printer"

FreeBSD has its own older `lp` command, which doesn't know about CUPS printers.

FIX: use the full path to the CUPS one:

```bash
/usr/local/bin/lp -d PDF file.pdf
```

### 5. Issue: strange file names without a job number

The first PDF was named `default-testpage.pdf__al_bin_pdf-to-nas.pdf`. That was with the `CUPS-PDF_opt.ppd` driver, whose own defaults seem to override `cups-pdf.conf`.

FIX: switch the driver:

```bash
lpadmin -p PDF -m CUPS-PDF_noopt.ppd
```

### 6. Issue: Mac says "Unable to communicate with printer"

```bash
% curl -sI http://192.168.1.241:631/printers/PDF | head -1
HTTP/1.1 403 Forbidden
```

A `403` means the Mac reaches CUPS, but CUPS refuses it. My Mac was on `192.168.2.x`, and only `192.168.1.x` was allowed.

FIX: change the `Allow` line as shown in step 6.

### 7. Issue: the PDF is on the NAS but won't open

The PDFs were saved as private files (`-rw-------`), and the first version of the script used `cp`, which kept those permissions.

FIX: use `umask 002` and `cat` as in step 4, then repair the existing files:

```bash
chmod 664 /skeleton/pdfs/*.pdf
```

---

## Good to know

- **NAS offline:** new PDFs wait in `/var/spool/pdfqueue` and are copied with the next print after the NAS is back. If the host booted while the NAS was off, restart the jail once the NAS is mounted.
- **Print history:** CUPS keeps the original print data for about a day. To turn that off, add `PreserveJobFiles No` to `cupsd.conf` and restart `cupsd`.
