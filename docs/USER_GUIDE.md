# LockWall — User Guide

> **Version:** 2.7.2
> **Date:** 2026-09-21

---

## Table of Contents

1. [Introduction](#introduction)
2. [System Requirements](#system-requirements)
3. [Installation](#installation)
4. [First Login & Initial Setup](#first-login--initial-setup)
5. [Web Interface](#web-interface)
6. [Service Management](#service-management)
7. [Operations (Backup, Update, Uninstall)](#operations)
8. [Configuration](#configuration)
9. [Notifications](#notifications)
10. [GeoIP](#geoip)
11. [Detection Features](#detection-features)
12. [Firewall Rules](#firewall-rules)
13. [CSV Export](#csv-export)
14. [API Tokens](#api-tokens)
15. [Whitelist](#whitelist)
16. [Logs and Diagnostics](#logs-and-diagnostics)
17. [Troubleshooting](#troubleshooting)
18. [Security Recommendations](#security-recommendations)
19. [Before Production Checklist](#before-production-checklist)
20. [Privacy and Data Processing](#privacy-and-data-processing)
21. [FAQ](#faq)

---

## Introduction

**LockWall** is a Windows service that protects Windows Server from brute-force attacks against remote access services. It monitors Windows Event Log in real-time, detects failed login attempts, and automatically blocks attacking IP addresses via Windows Firewall.

### What LockWall Protects

- 🖥️ **RDP** (Remote Desktop Protocol) — Event ID 4625 in Security Log
- 📧 **OWA** (Outlook Web Access) — Event ID 4625 from IIS worker (w3wp.exe)
- 🗄️ **SQL Server** — Event ID 18456 in Application Log
- 🔑 **SSH** (Windows OpenSSH Server) — Event ID 4 in the OpenSSH/Operational log
- 🪪 **AD FS** (Active Directory Federation Services) — events 411 and 1202 in the Security log (3.0.0)

### Why You Need It

RDP brute-force is the **#1 attack** on Windows servers. Bots scan the internet for open port 3389 and continuously attempt password guessing 24/7. Without protection, any Windows server with a public IP will receive **hundreds of thousands of login attempts per day**.

LockWall:
- Blocks attackers **before** they crack the password
- Reduces server load (attacks don't reach Windows authentication)
- Protects against **password spray** attacks (multiple usernames from one IP)
- Catches **slow brute force** too: an address that keeps trying below the regular limit (2.8.1)
- Escalates block duration for repeat offenders (Progressive Blocking)
- Notifies administrators via Telegram and Email

### How It Works

```
[Attacker] → [Windows Event Log] → [LockWall Detector]
                                          ↓
                                 Threshold exceeded?
                                          ↓
                                 [Windows Firewall: BLOCK]
                                          ↓
                                 [Notification: Telegram/Email]
```

---

## System Requirements

| Requirement | Minimum | Recommended |
|------------|---------|-------------|
| **OS** | Windows 10 / Server 2016 | Windows 11 / Server 2022 |
| **CPU** | 1 core | 2 cores |
| **RAM** | 256 MB | 512 MB |
| **Disk** | 100 MB | 500 MB (for logs) |
| **Privileges** | Administrator | Administrator |
| **Network** | — | Internet (for online GeoIP) |
| **Audit** | Logon auditing must be enabled |

LockWall automatically checks and enables (if needed):
- **Audit Logon** (Logon Failure) — for Event 4625
- **Audit Account Logon** — extended auditing

---

## Installation

### Quick Start

1. **Download** `LockWall-Setup-x64.msi` from the official GitHub Releases page:
   https://github.com/SMSerg2000/LockWall/releases/latest
   *(or from https://lockwall.app — do not use third-party mirrors)*

   The file name is the same for every release. From 3.1.0 the installer names its
   version: on the first screen (*Welcome to the LockWall 3.1.0 Setup Wizard*) and,
   before you run it, in the file properties (right-click the file, **Properties**,
   **Details**, the **Subject** line).
2. **Run the installer** as Administrator and accept the license. It will:
   - install LockWall to `C:\LockWall`;
   - register the Windows service named `LockWall`;
   - generate the default `config\config.yaml`;
   - start the service automatically.
3. **Open the web interface**: http://127.0.0.1:8880/
4. **Login**: `admin` / `lockwall`
5. **Change the password immediately** — LockWall forces this on first login.

### Step 1: Whitelist (CRITICAL!)

⚠️ **Add your network to the whitelist as soon as possible**, or you may lock yourself out!

Use **Settings → Whitelist** in the web UI (a click on **IP / CIDR** sorts the list by address, 3.4.0), or edit
`C:\LockWall\config\config.yaml`:

```yaml
whitelist:
  - 127.0.0.1
  - "::1"
  - 192.168.1.0/24      # Your local network
  - 10.0.0.0/8          # VPN
  - 203.0.113.5         # Your public IP
```

After changes — restart the service:
```powershell
lockwall.exe restart
```

---

## First Login & Initial Setup

### 1. Open Web Interface

After installation, open browser: **http://127.0.0.1:8880/**

### 2. Login

| Field | Default Value |
|-------|---------------|
| Username | `admin` |
| Password | `lockwall` |

### 3. Change Password (Forced)

On first login, LockWall **forces** redirect to change-password page. You cannot use the application without changing the default password — this protects against default credentials.

⚠️ Don't enter the same password `lockwall` as new — it will be rejected.

### 4. Configure Whitelist

If you haven't added your network yet — do it now via `config.yaml` or **Blocked IPs** → **Add to Whitelist**.

> **Note:** the session **SECRET_KEY is generated and persisted automatically** — no action needed. (Older guides mentioned a "Generate" button; it was removed once the key became automatic.)

---

## Web Interface

**Banners at the top of every page.** Problems that need you, such as a firewall that is off or a
Security log that keeps less than a day, appear as red or amber banners at the top of every page.
Since 3.2.2 they change as soon as a button has done its work: after *Enable*, *Fix*, *Raise the
log* or any other action, the page reads the banners again, so a problem that is solved goes away
at once and one that is not stays. Before 3.2.2 a banner stayed until the page was reloaded. The
cross on a banner hides it until the next page or the next action.

### Dashboard (`/`)

Main monitoring panel:
- **Statistics**: total attempts, blocked IPs, unique attackers
- **Top Attackers**: IPs with most attempts and their location: country and city (via GeoIP)
- **Protection Status**: RDP / OWA / SQL modules active state
- **Recent Activity**: 24-hour graph

### Blocked IPs (`/blocks`)

IP block management:

| Column | Description |
|--------|-------------|
| IP / CIDR | Address or subnet |
| Location | Country and city (via GeoIP) |
| Source | RDP / OWA / SQL / SSH / AD FS badge |
| Strikes | Number of times this IP was blocked |
| Attempts | Failed attempts count |
| Blocked At | Block timestamp |
| Unblock At | Auto-unblock time (or Permanent) |
| Actions | Unblock / Make Permanent / Make Temporary |

**Manual Block**: "Add Block" form — enter IP or CIDR (e.g., `203.0.113.0/24`), select duration
(30 min, 1 hour, 6 hours, 24 hours, 7 days, permanent).

**Sorting**: click **IP Address** to sort by address, **Actions** to sort by block type, the
one its button shows (∞ for a temporary block, a clock for a permanent one): temporary blocks
first, click again for permanent first (2.9.3). After Make Permanent, Make Temporary or Unblock
the page returns to where you were and keeps the sort order, so with temporary blocks first you
can make them permanent one after another in the same place.

**CIDR Support**: block entire subnets with one rule.

### Analytics (`/stats`)

Attack statistics graphs (Chart.js):
- **Line chart**: hourly login attempts (last 24 hours)
- **Bar chart**: daily activity + unique IPs
- **Doughnut chart**: top-10 attacking countries

Period selectable from dropdown. Auto-refresh every 60 seconds.

### Logs (`/logs`)

Application log viewer (`logs/lockwall.log`):
- **Live updates** every 5-60 seconds (configurable)
- **Level filter**: ERROR (red), WARNING (yellow), INFO (blue)
- **Text search** with highlight
- **Efficient reading**: only last N lines

### Settings (`/settings`)

`config.yaml` editor (admin only).

Sections:
- **Detection** — thresholds, time window, block duration, the longest block for your own network
- **Whitelist** — trusted IPs/CIDRs
- **Web Interface** — host and port
- **OWA Protection** — toggle (requires restart)
- **SQL Server Protection** — toggle (requires restart)
- **SSH Protection** — toggle (requires restart; needs Windows OpenSSH Server)
- **GeoIP** — online/local mode
- **Notifications** — Telegram, Email
- **Logging** — log level

After save, **Save & Restart Service** restarts the service.

### Health (`/health`)

System diagnostics:
- ✅ **Windows Firewall state** — see below
- ✅ **Audit policy** — failed logons are audited (event 4625)
- ✅ **Security log** — Windows is still writing the log LockWall reads RDP/OWA
  attacks from — see [If Windows stops writing the Security log](#if-windows-stops-writing-the-security-log)
- ✅ **AD FS** (only on a server with AD FS, 3.0.0) — failure reasons of today and the last
  7 days, auditing, domain outages — see [AD FS protection](#ad-fs-protection-300)
- ✅ Database accessible
- ✅ Firewall sync (DB ↔ netsh)
- ✅ Notifications (Telegram + Email)
- ✅ Disk space
- ✅ Service status
- ✅ Uptime
- ✅ Version

#### If Windows Firewall is switched off

LockWall blocks attackers by writing Windows Firewall rules. **If the firewall is
disabled, those rules exist but are never enforced** — attacks are detected and
logged, notifications arrive, the dashboard fills up, and the traffic keeps
flowing. The server looks protected while it is not.

LockWall now says so out loud: in the log at service start, in a red banner on
**every page** of the web interface, on this page, and on the installer's final
screen.

A quieter case is a profile the server is not using right now: say, Domain on a
server that is not in a domain, or Public while the network is Private. Blocks work,
but would stop if the network type changes (the server joins a domain, gets a new
network card, or Windows identifies the network differently after a restart). Since
2.9.6 this gets an amber banner on every page and the same *Enable Windows Firewall*
button on this page. Turning on a profile that is not in use changes nothing for
current connections.

Since 3.2.0 such a profile also gets one warning in Telegram/Email when LockWall starts,
one when another unused profile is switched off, and a message when every profile is on
again, with no hourly reminders: it is a server setting, not an outage. It still matters:
when a domain member loses its domain controller, Windows treats its network as Public,
and if that profile is off, the firewall and every block stop working. If Group Policy
turned the profile off, a local switch cannot win against it: Windows answers "Ok." and
keeps the profile off. LockWall now tells a local setting from a policy. A profile turned
off by Group Policy is marked so on this page and in the banner, the button leaves it
alone, and the advice is to change the GPO (Windows Defender Firewall with Advanced
Security, Windows Defender Firewall Properties, the profile's tab, Firewall state: On).
After the button is used, LockWall checks the firewall again; a profile that is still off
is reported as not enabled, and the automatic revert covers only the profiles that did go
on.

Since 2.5.1 it also keeps watching **while it runs**: the state is re-read every five
minutes, and since 2.7.3 a lighter check runs every ten seconds in between, so a firewall
switched off even for a minute is noticed. If someone switches the firewall off, an ERROR
goes to the log and an alert to Telegram/Email (if configured), with a reminder every
hour while it stays off and a message when it is back on. The alert points you to the
Windows Firewall event log (*Applications and Services → Microsoft → Windows → Windows
Firewall With Advanced Security → Firewall*, events 2003/2082), which names the account
that changed the setting. The startup warning goes to Telegram/Email too.

**Turning it on from the Health page** (button *Enable Windows Firewall*, or
`lockwall.exe enable-firewall` on a server without a browser):

1. **Pre-flight report.** You see which ports are currently listening. This
   matters: with the firewall on, inbound traffic is blocked by default, so
   anything without an allow rule — SMTP, SQL, SMB, a custom service — becomes
   unreachable. Read this list before you continue.
2. **Your RDP is protected first.** LockWall reads the **real** RDP port from the
   registry (not just 3389) and creates an allow rule for TCP and UDP, inbound
   and outbound, *before* switching the firewall on.
3. **Safety net against locking yourself out.** After enabling, the firewall
   switches back off automatically within 10 minutes unless you confirm that
   access still works — the *Confirm* button, or `lockwall.exe confirm-firewall`.
   Lost your session? Do nothing: the server reverts on its own. The window is
   configurable via `firewall.revert_timeout_minutes`.

Blocked attackers stay blocked throughout: Windows evaluates block rules before
allow rules, so the RDP allow rule does not weaken protection.

> ⚠️ LockWall **never** enables the firewall on its own. It changes the
> reachability of every service on the machine, so it is always your decision.

#### If a block cannot be written to the firewall (3.1.0)

LockWall keeps the blocked addresses of each duration in one Windows Firewall rule
(`LOCKWALL_BLOCK_PERMANENT`, `LOCKWALL_BLOCK_7D` and so on) and rewrites the rule when an
address is added or removed. Since 3.1.0 it checks every write: the addresses have to be in
the rule afterwards. If they are not, the address is not counted as blocked, and you get a
critical alert **Blocks are NOT being applied** that names the rule and the reason. It comes
again once an hour while this lasts, and **Blocks are applied again** follows when a block
goes through.

Before 3.1.0 a rule stopped growing at several hundred addresses, when the `netsh` command that
writes it became too long. Depending on the Windows version, the command either failed with an
error or reported success and left the rule as it was: new attackers were detected and reported
as blocked, but stayed unblocked, and nothing said so. A long list is now written through the
Windows Firewall COM interface, which has no such limit.

When Windows does not answer a question about the rules in time, LockWall keeps the last list
it read and waits; it does not take the silence for an empty rule. Before 3.1.0 such a moment
removed every block from LockWall's records and, five minutes later, wrote them back as
*Synced from firewall*, without their reasons.

Sometimes the rule is fine and Windows itself refuses (3.2.0): COM cannot start, or a new process such as
netsh cannot start (code 0xC0000142). The usual cause is that Windows has run out of desktop heap, the
memory that all services share for their windows and consoles; a process that leaks consoles can use it up.
Restarting the LockWall service does not help then, only restarting Windows does, and the alert says so and
gives the COM error code. If COM fails while the list still fits a netsh command, LockWall writes it
through netsh and checks it the same way. The alert also survives a restart of the service or of Windows:
**Blocks are applied again** comes with the first block written after it.

LockWall also watches the System log for Win32k event 243, which Windows writes when the desktop heap runs
out, and sends the warning **Windows ran out of desktop heap** at once. The event can come well before
blocks start to fail. Restart Windows when you can; if the warning keeps coming back after a restart, some
process on the server is using up the heap; a growing number of conhost.exe processes is the usual sign.

#### If the firewall is on but lets inbound traffic in

Windows Firewall can be switched on and still let almost everything through: each profile (Domain, Private,
Public) has a *default inbound action*, and if it is **Allow**, every inbound connection that no rule
explicitly blocks gets in. LockWall's blocks keep working - Windows evaluates block rules first - but every
other listening port is open to the network: SMB, RPC, SQL Server, a backup agent. Windows Security shows
this in red. Before 2.8.2 LockWall showed green, because it only checked whether the firewall was on.

Since 2.8.2 LockWall reads the default inbound action of every profile. When the
**active** profile allows inbound connections by default, you get a line in the log,
an amber banner on every page, a warning on this page and in
`lockwall.exe firewall-status`, and one alert to Telegram/Email. A switch from Block to
Allow while the service runs is noticed within ten seconds; a switch back gets a
message too. A profile the server is not using right now that is set to Allow does not
expose anything yet, but would if the network type changes: since 2.9.6 it gets an amber
banner and the same *Block inbound by default* button (before, only a line in the log).

**Switching to Block** (button *Block inbound by default* on this page, or
`lockwall.exe block-inbound`) follows the same safe path as turning the firewall on:

1. **What will close.** Every listening port is matched against the allow rules of the
   active profile: green stays reachable, red will stop answering from the network.
   The match is a best-effort estimate (port, protocol, program, service); when in doubt
   it shows red. Add allow rules for anything that must stay reachable *before* you switch.
2. **Your RDP first.** An allow rule for the real RDP port is created before anything changes.
3. **Safety net.** Inbound returns to Allow automatically within 10 minutes unless you
   confirm that access still works (*Confirm*, or `lockwall.exe confirm-firewall`).

Outbound stays as it was. If the setting comes from Group Policy, LockWall does not touch
it and tells you to change it in the GPO. Before 3.2.0 this missed a policy for the Private
profile: LockWall looked for it under the name the local settings use (StandardProfile),
while Group Policy writes PrivateProfile.

#### If Windows stops writing the Security log

LockWall sees RDP and OWA attacks in one place only: the Windows **Security**
event log (event 4625, a failed logon). If Windows stops writing that log, LockWall
is blind to those attacks — and nothing else looks wrong: the service is running,
its log is clean, the dashboard stays green. SSH and SQL Server attempts come from
other logs and are not affected.

The usual cause is a log setting: **"Do not overwrite events (Clear logs manually)"**. When such
a log reaches its maximum size, Windows writes one last event — 1104, *"The security log is now
full"* — and then records nothing at all, not even failed logons. A server can stay in this
state for a long time without anyone noticing.

Since 2.7.0 LockWall checks this at start and every five minutes, the same way it
watches the firewall:

- **The log has stopped** (full, "Do not overwrite") or **has been silent for more
  than a day** — an ERROR in the log, a red banner on every page, an alert to
  Telegram/Email, a reminder every hour, and a message when Windows writes again.
- **The log is set to "Do not overwrite" but still has room** — a yellow banner and
  a single alert, so you can fix it before it fills up.
- **Failed-logon auditing is switched off while LockWall runs** (by an
  administrator or a Group Policy) — LockWall switches it back on if
  `audit.auto_enable` is `true` (the default) and tells you; otherwise it raises the
  alarm. If the "switched back on" message keeps coming, a Group Policy is turning
  auditing off — fix it there.

**Fixing it** — the *Fix the Security log* button in the *Windows Security log*
section of this page, or `lockwall.exe fix-security-log` on a server without a
browser:

1. LockWall saves a copy of the current log to its `data` folder
   (`security-log-<date>-<time>.evtx`) — the events in it may matter for an
   investigation;
2. switches the log to **"Overwrite events as needed"**; the maximum size stays as
   it is;
3. checks that the change stuck and that Windows writes new events again.

If the mode is enforced by Group Policy, LockWall does not touch it and tells you
where to change it (*Computer Configuration → Administrative Templates → Windows
Components → Event Log Service → Security*). If the mode comes back by itself after
a fix, a policy is setting it — look there.

> ⚠️ LockWall **never** changes the log mode on its own: some organisations keep
> "Do not overwrite" on purpose, for audit requirements. It tells you, and fixes it
> when you ask.

**When the log keeps less than a day (3.2.0).** A log set to overwrite does not stop, but once it
reaches its maximum size it forgets: the oldest events go first. On a busy server the default 20
MB may hold only a few hours. Detection does not suffer, since LockWall reads new events every
second, but an investigation does. By the time you look for a logon from last night, it may
already be gone. If the log is full and its oldest event is younger than 24 hours, LockWall says
so in an amber banner, in the *Windows Security log* section of this page, in `lockwall.exe
security-log-status` and once a day in its log. The advice names a size that would keep a day at
the current rate and the `wevtutil` command that sets it, or the Group Policy setting if the size
comes from a policy. When most of the latest events come from the Windows Filtering Platform
(event 5156, "a connection was allowed"), the advice also gives the `auditpol` command that turns
that audit off: LockWall does not use those events, and they can fill almost the whole log. A log
that was cleared recently and is still filling up is not reported.

A log of 4 GB, the largest size LockWall suggests, that still keeps less than a day (3.4.0) has no
banner: its size is not the problem. This page says which events fill it. On an AD FS server these
are usually events 501, 510 and 410 of the AD FS audit, which LockWall reads for failed sign-ins:
leave that audit on. Every sign-in writes about a dozen of them, so the log grows with the number
of sign-ins, and an application that asks for a new token on every call fills it fastest.

**Raising it with one click (3.2.1).** Next to the advice, the *Windows Security log* section has
a *Raise the log to ...* button, and `lockwall.exe raise-security-log` does the same on a server
without a browser. It sets the maximum size to the size the advice names, but not above 1 GB: a
larger log is slow to open and takes room on small disks, and a log that needs more than 1 GB for
a day is usually filled by one noisy audit, which is the thing to turn off. No events are removed;
the log fills the new room over the next hours, so a day of history builds up in a day. The amber
banner goes away at once, because the log is no longer full. LockWall checks that Windows took the
new size and records the action in the Audit Log. It refuses, and says why, if Group Policy sets
the size (a local change would be reverted), if the log is set to "Do not overwrite events" (fix
that first with the Fix button) or if less than 2 GB of the disk that holds the log would stay
free once the log has grown. Only an administrator can press it.

LockWall never changes the size by itself, only when an administrator presses the button or runs
the command, and it does not touch the audit settings. It sends no alert about a short history:
the history can hover around one day, and such an alert would keep coming and going.

**When only failed logons are audited.** Windows audits successful logons too by default, so a
live server writes dozens of events an hour and a day of silence means a problem. When the audit
policy records only failed logons, the log is fine, but a day without RDP attacks leaves it empty,
and LockWall used to report it as silent. Worse, the alert about a successful logon after failed
attempts cannot work there: it reads event 4624, which Windows does not write. Since 2.9.6
LockWall checks this too. With successful logons not audited, a quiet log is not an alarm; instead
an amber banner and the *Audit successful logons* button on this page (or `lockwall.exe
enable-success-audit`) turn it on. Failed-logon auditing stays as it is, and LockWall does not
change this setting on its own: on a busy server event 4624 makes the log turn over faster.

Check any server by hand: `lockwall.exe security-log-status` (as administrator), or
`wevtutil gl Security` (look for `retention: false`) and the newest event in
*Event Viewer → Windows Logs → Security*.

#### Microsoft Defender: what it finds and when it is switched off

Since 2.7.3 LockWall reads the Microsoft Defender event log once a minute and reports,
through the same Telegram/Email channels and in its own log:

- **a detection** — the threat name and severity, where it was found, the process and
  user it ran under, and what Defender did (quarantined, removed, blocked, or could not
  remove). If the threat ran inside SQL Server, the message says so: someone with a
  SQL Server login started it. If it came from the web server process (`w3wp.exe` of IIS,
  or `php-cgi.exe` under it), the message says that this looks like a break-in through a
  website on the server (3.2.3). Four or more detections within a minute come as one
  digest; after ten alerts in an hour the rest go to the log only.
- **detections that keep coming** (3.2.3) — while Defender keeps finding threats, once an
  hour comes the reminder *Microsoft Defender keeps finding threats*: how many detections
  since the first one, how many since the last message, how many were not sent one by one
  because of the ten-an-hour limit, and the latest one. An hour without new detections
  ends the series.
- **high or severe detections of the last 24 hours** (3.2.3) — a red banner on every page
  with their number and the latest one, until a day has passed since the last of them. The
  banner comes back after a restart of the service: LockWall reads the last day of the
  Defender log when it starts.
- **a detection of LockWall itself** (3.2.4) — when the main file is LockWall's own
  `lockwall.exe` (of the service, or the temporary copy that installs an update), it comes
  as an ordinary alert, without the banner and without the hourly reminder. Until LockWall
  is code-signed, Defender sometimes takes it for a threat of severe level, and a false
  alarm of a break-in would teach you to ignore the red banner. Any other file in the same
  folders is treated like any detection.
- **real-time protection switched off** — also malware or virus scanning switched off,
  an engine failure, the Defender service not running, or Defender disabled by policy:
  an alert, a red banner on every page, a reminder every hour, and a message when
  protection is back.
- **a setting that weakens Defender** — cloud-delivered protection, automatic sample
  submission, PUA blocking or Tamper Protection switched off, a `Disable…` policy set,
  an exclusion added. Changes in the other direction go to the log only.
- **a change reverted by Tamper Protection**, and **an emptied Defender event log**;
- **LockWall's folder is not excluded in Defender** (3.4.1) — a reminder once a day until the folder is
  on the list, and one message when it is. LockWall is not code-signed yet, and Defender can take an
  update of it for malware and delete `lockwall.exe`: the folder stays, nothing blocks attackers any
  more, and there is nobody left to send an alert. Add the folder in Windows Security → Virus & threat
  protection → Manage settings → Add or remove exclusions → Add an exclusion → Folder. LockWall reads
  the list from the registry (your own exclusions and those set by Group Policy) and stays quiet while
  Defender is off.

A setting that keeps flipping by itself (Defender can re-initialise Tamper Protection every
few minutes) is reported twice; the third time LockWall says it is muting that setting and
writes further flips to the log only, until the setting has stayed unchanged for a day
(2.7.4).

Right after Windows starts, Defender can switch Tamper Protection off for a few minutes and
then back on. LockWall starts at about the same time and used to send an alarming "settings
were weakened" message, while the switch back on went only to its log. Since 3.2.0 a weakened
setting in the first ten minutes after Windows starts is checked again five minutes later, by
reading that very value from the registry: if it is back, there is a line in the log and no
alert; if it is still weakened, or cannot be read, the alert goes out and says that it was
checked again.

On a server with another antivirus the Defender service is usually disabled; LockWall
notes that once at start and stays quiet. LockWall never changes anything in Defender.

Why: attackers often switch Defender off before they go further. The Defender event log
records all of it, but hardly anybody reads that log. The hourly reminder and the red banner
are there because a single alert is easy to miss in a busy chat.

Switch it off in **Settings → Microsoft Defender** or in `config.yaml`:

```yaml
defender:
  enabled: false
```

To keep the watch and drop only the daily reminder about the exclusion, leave `enabled` on
and set `exclusion_reminder: false`, then restart the service.

Check any server by hand: `lockwall.exe defender-status` (as administrator) — the service
state, real-time protection, and the detections of the last 24 hours.

### Updates (About page, Settings → Updates)

LockWall can tell you when a new release is out and install it for you. **Both are
off by default**: the site promises no telemetry and no phone-home, so the first
outbound request is your decision.

**What checking does.** Every 10 minutes the service fetches two small files from
the LockWall release page on GitHub — the release manifest and its signature — and
compares the version with the one installed. Nothing about your server is sent;
the request carries the LockWall version in its `User-Agent` and nothing else, and
GitHub sees your IP address as with any download. A banner on every page and the
About page show what was found.

**What installing does.** The signed installer is downloaded and verified, then LockWall waits for a
quiet moment — two minutes without new blocks, at most half an hour — copies itself aside, and a
one-off scheduled task runs the installer silently. The service restarts for about a minute;
**blocked IPs stay blocked** throughout, because the rules live in Windows Firewall. Then LockWall
checks that the new version is actually running — and, since 2.7.3, that it is **still** running two
minutes later with its protection engine active: an antivirus can remove a fresh build seconds after
it starts, and the updater of earlier versions had already reported success by then. If the service
dies in those two minutes, or the engine does not come up, the previous files are put back and the
service is restarted on the old version. The outcome goes to the log (`logs\update.log`), the About
page and Telegram/Email.

**If an installation fails** (the installer reports an error or hangs for 15 minutes, or the new
version does not stay up), LockWall puts the service back on the old version and, since 2.8.5, does
not try the same version again by itself until Windows restarts or 24 hours pass. Before that the
updater tried again every ten minutes, and while Windows Installer hung, an attempt could leave the
service stopped for 15 minutes. The alert and the About page say when the next automatic attempt
comes; **Install now** on the About page, or `lockwall.exe update`, tries at once.

**If an installation never starts** — the installer cannot be downloaded, the update task cannot be
created or does not run — the server stays protected by the old version, and since 3.4.1 it says so:
three hours after a new version is found and still not installed, an alert names the reason, once a
day until the update is in place. Before, that was only a line in the log, and from outside such a
server looked like one without LockWall.

**Why you can trust what arrives.** Every release manifest is signed with a key
whose public half is built into LockWall. The signature is verified before the
manifest is even parsed; the installer must match the size and SHA-256 from the
signed manifest; HTTPS is enforced through redirects; an older version is never
installed. A hijacked download location, a tampered file or a manifest signed with
somebody else's key all end the same way: nothing is installed. Right before the
installer runs — minutes or half an hour after the download — the file is checked
against the signed manifest once more, and the folder the updater runs from is
restricted to SYSTEM and administrators (2.7.1). A manifest whose signature does
not verify, or an installer that does not match it, raises an alert in
Telegram/Email, at most once a day, so a tampered file or a broken release upload
is not just a line in a log nobody reads.

**Waves.** Releases reach the `beta` channel first (pick two or three servers for
it; beta builds live in a separate pre-release and never appear as the latest
public download), then a growing share of `stable` servers. Which servers are in a wave is
computed locally from each server's own random identifier; no server names travel
anywhere. *Install now* on the About page skips the wait for your turn.

The About page also shows whether the version you are running is a **pre-release** (newer
than the one in the stable channel, given to beta servers first) or the **stable** one.
The label is about the installed version, not about the channel you selected: when your
pre-release is released to everybody, the label becomes *stable* on its own, because it is
the same file — what reaches stable is byte for byte what was tried on beta. If LockWall
cannot tell what is in the stable channel (checks off, no network, own mirror), no label
is shown.

Commands for servers without a browser: `lockwall.exe check-update` looks and
installs nothing; `lockwall.exe update` installs now.

> ℹ️ Automatic updates can only update a version that already has them: 2.6.0 has
> to be installed by hand once. After a rollback Windows Installer may still list
> the new version in *Programs and Features*; the next update straightens it out.

### Audit (`/audit`)

Admin action log (admin only):
- Who did what (login, block, unblock, settings change)
- Filters: user, action, period
- CSV export

### Users (`/users`)

User management (admin only):
- Add/delete users
- Change role (Admin / Viewer)
- Reset password (with must_change_password flag)
- **API Tokens** — generate and revoke

### About (`/about`)

Version, description, changelog.

### Change Password (`/change-password`)

Always available from navbar (key icon).

---

## Service Management

The **MSI installer** registers, starts, and (when you uninstall via Add/Remove
Programs) removes the Windows service for you — most users never need these commands.
They are for advanced or manual control. All commands run as Administrator:

| Command | Action |
|---------|--------|
| `lockwall.exe status` | Status (Running/Stopped) |
| `lockwall.exe start` | Start service |
| `lockwall.exe stop` | Stop service |
| `lockwall.exe restart` | Restart service |
| `lockwall.exe test-notify` | Send a test Telegram/Email notification |
| `lockwall.exe firewall-status` | Show the Windows Firewall state — are blocks actually enforced? |
| `lockwall.exe enable-firewall` | Turn Windows Firewall on safely (keeps RDP reachable) |
| `lockwall.exe block-inbound` | Block inbound connections by default when the firewall is on but lets them in (keeps RDP reachable) |
| `lockwall.exe confirm-firewall` | Confirm access still works, cancelling the automatic revert |
| `lockwall.exe security-log-status` | Is Windows writing the Security log? (exit code 0 = yes, 1 = LockWall is blind) |
| `lockwall.exe enable-success-audit` | Audit successful logons too (event 4624, for the guessed-password alert) |
| `lockwall.exe adfs-status` | AD FS protection: auditing, sign-in failures today and this week (exit code 0 = fine, 1 = LockWall cannot see AD FS attacks or AD FS lost its domain, 2 = no AD FS on this server) |
| `lockwall.exe enable-adfs-audit` | Audit AD FS sign-ins: Application Generated success and failure (events 411 and 1202) |
| `lockwall.exe fix-security-log [-y]` | Save a copy of the Security log and switch it to "Overwrite events as needed" |
| `lockwall.exe raise-security-log [-y]` | Raise the maximum size of a Security log that keeps less than a day to the size the advice names, up to 1 GB |
| `lockwall.exe check-update` | Check whether a newer release is available (installs nothing) |
| `lockwall.exe update [-y]` | Download, verify and install the latest release now |
| `lockwall.exe run --web` | Console mode (debugging) |
| `lockwall.exe run --dry-run --web` | Test without real blocking |

**Advanced (manual install without the MSI):** `lockwall.exe install` registers the
service (Automatic — Delayed Start) and `lockwall.exe uninstall` removes it.

### View in services.msc

After installation, the service appears as:
- **Name**: `LockWall`
- **Display Name**: `LockWall - Windows Server Protection`
- **Startup Type**: Automatic (Delayed Start)

Windows starts the service a couple of minutes after boot, which keeps the boot light on
modest servers. Since 2.7.2 nothing is lost in those minutes: on its first start after a
reboot LockWall reads the logs back to the moment Windows started (never further back than
the counting window), so failed logons made before the service was up are counted too. A
restart of the service re-reads nothing, so no attempt is counted twice.

---

## Operations

### Backup

Recommended files to back up regularly:

- `C:\LockWall\config\config.yaml` — your settings (whitelist, thresholds, notifications)
- `C:\LockWall\data\lockwall.db` — blocked IPs, history, users, audit log
- *(optional)* `C:\LockWall\logs\` — application logs

To **restore**, stop the service, copy the files back, then start it:
```powershell
lockwall.exe stop
REM ...copy config.yaml / lockwall.db back into place...
lockwall.exe start
```

**If the database cannot be read** (since 2.7.3). A damaged `lockwall.db` used to leave the service
"Running" while the protection engine could not start: nothing was blocked, the web console did not
open and no alert was sent. Now LockWall sets such a file aside as
`data\lockwall.db.unreadable-<date>-<time>` (keep it until you know what damaged it), starts with an
empty database and sends an alert. Lost: the history of attempts and blocks, web users and API
tokens — the admin password is back to the default and must be changed at the first login. Kept:
active blocks, which live in the Windows Firewall rules and are read back from there. If the engine
still cannot start for any reason, an alert goes out on the third failed attempt and when LockWall
gives up, at most once an hour.

### Updating

Download the new release from the **official** [GitHub Releases](https://github.com/SMSerg2000/LockWall/releases) (verify its SHA-256), then run the new **`LockWall-Setup-x64.msi`**. The installer stops the old service, replaces the program, and starts the new version automatically — **your `config.yaml` and `data\lockwall.db` are preserved**. No need to uninstall first.

The update runs unattended: it asks nothing and needs no answers. Blocked IPs stay
blocked throughout, because the firewall rules live in Windows itself rather than
inside LockWall.

To check which version a server is on without opening the web interface, look at
the service description: **services.msc → LockWall → Properties**. It carries the
running version number and is refreshed at every start.

### Uninstall

Remove LockWall via **Settings → Apps** (or *Programs and Features*) → **LockWall** → **Uninstall**. This stops and removes the Windows service and deletes the program files.

The firewall rules are **kept** — deliberately. Removing them would unblock every
attacker LockWall has ever caught, in one step, at the exact moment protection
stops running. To remove them anyway:
```powershell
netsh advfirewall firewall delete rule name=LOCKWALL_BLOCK_30M
netsh advfirewall firewall delete rule name=LOCKWALL_BLOCK_1H
netsh advfirewall firewall delete rule name=LOCKWALL_BLOCK_6H
netsh advfirewall firewall delete rule name=LOCKWALL_BLOCK_24H
netsh advfirewall firewall delete rule name=LOCKWALL_BLOCK_7D
netsh advfirewall firewall delete rule name=LOCKWALL_BLOCK_PERMANENT
```
Your config and database remain in `C:\LockWall` — delete the folder if you no longer need them.

---

## Configuration

File: `C:\LockWall\config\config.yaml`

Every setting, with its default and a short explanation, is in `C:\LockWall\config.example.yaml`
(since 3.0.0); the installer refreshes it on every update. LockWall does not read that file: copy
what you need into `config.yaml` and restart the service. Write down only what you want different:
a setting you leave out keeps its default and gets the new one when an update improves it.

A config for other servers: copy `config.yaml` from a server you have set up, then type the
Telegram token in plain text (and the email password, if email is on). On the server they were
saved on, LockWall stores them encrypted with that computer's key, and another computer cannot
read them.

### Key Sections

#### `detection` — Detection parameters

```yaml
detection:
  max_attempts: 5
  time_window_minutes: 10
  block_duration_minutes: 10080  # 7 days (0 = permanent)
  logon_types: [3, 8, 10]        # 3=Network, 8=Cleartext (OWA), 10=RDP
  counter_mode: shared           # shared or separate
```

> **Logon types and the protections that need them (3.2.0):** a failed OWA sign-in arrives
> as logon type 8. A failed RDP logon arrives as type 3 when RDP requires Network Level
> Authentication (NLA), and as type 10 when it does not. SMB and NTLM logons are type 3.
> When a protection that is on misses its type (OWA protection without 8, RDP with NLA
> without 3, RDP without NLA without 10, network protection without both 3 and 8),
> LockWall says so in four places. An amber banner on every page gives the number of such
> failed logons in the last 24 hours. The *Failed logons* check on the Health page turns
> amber. The log gets a warning at start and whenever the RDP setting changes. And
> `lockwall.exe security-log-status` names the gap. Early versions advised `logon_types:
> [10]` for mail servers; do not use it. It hides every failed OWA sign-in, while the log
> says *OWA protection ENABLED*. A number written as a string, such as `"10"`, is now read
> as the number; before 3.2.0 it made LockWall skip every logon.

#### `progressive_blocking`

```yaml
progressive_blocking:
  enabled: true
  levels: [60, 1440, 10080, 0]  # 1h, 24h, 7d, permanent
```

#### `spray_detection`

```yaml
spray_detection:
  enabled: true
  unique_usernames: 3
  block_duration_minutes: 0    # 0 = permanent
```

#### `slow_bruteforce` (2.8.1, inside `detection`)

```yaml
detection:
  slow_bruteforce:
    enabled: true
    max_attempts: 20         # failed logons from one address...
    time_window_hours: 24    # ...within this many hours, all sources together
```

#### `unknown_accounts` (3.3.0, inside `detection`)

```yaml
detection:
  unknown_accounts:
    enabled: true
    max_attempts: 5             # failures "no such account" from one outside address (3.3.4; 0: not counted)...
    unique_usernames: 5         # ...or different accounts that do not exist, from one address...
    time_window_hours: 24       # ...within this many hours
    block_duration_minutes: 0   # 0 = permanent
```

#### `unfamiliar_addresses` (3.4.0, inside `detection`)

```yaml
detection:
  unfamiliar_addresses:
    enabled: true
    max_attempts: 5             # failed logons (RDP, other network logons, SSH) from one outside address...
    time_window_hours: 24       # ...within this many hours
    known_days: 30              # an address with a successful logon in this many days is known
    block_duration_minutes: 0   # 0 = permanent
```

#### `subnet_blocking` (2.9.0, inside `detection`)

```yaml
detection:
  subnet_blocking:
    enabled: true
    min_addresses: 3            # different addresses of one /24 blocked...
    window_minutes: 60          # all blocked now count; plus those unblocked within this many minutes (0: none)
    block_duration_minutes: 1440  # one day; 0 = permanent
```

#### `success_after_failures` (2.9.0, inside `detection`)

```yaml
detection:
  success_after_failures:
    enabled: true
    min_failures: 3             # failed logons from the address...
    window_minutes: 60          # ...within this many minutes before a successful one
```

#### `whitelist_flood` (3.0.0, inside `detection`)

```yaml
detection:
  whitelist_flood:
    enabled: true
    min_failures: 50     # this many failed logons from one whitelisted address...
    window_minutes: 10   # ...within this many minutes raise an alert
```

A whitelisted address is never blocked. When it fails this often, LockWall sends an alert 🔁
(once an hour per address) with the user names it tried — see
[Whitelisted addresses that keep failing](#whitelisted-addresses-that-keep-failing-300).

#### `local_addresses` (3.0.0, inside `detection`)

```yaml
detection:
  local_addresses:
    max_block_minutes: 1440   # one day; 0 = no limit, blocked like any other address
```

The longest automatic block for an address of your own network — see
[Your own network is blocked for a day at most](#your-own-network-is-blocked-for-a-day-at-most-300).

#### `whitelist`

```yaml
whitelist:
  - 127.0.0.1
  - "::1"
  - 192.168.1.0/24
```

#### `web`

```yaml
web:
  enabled: true
  host: 127.0.0.1              # 0.0.0.0 for external (NOT RECOMMENDED)
  port: 8880
  # secret_key is generated and persisted automatically on first run — no need to set it
```

#### `auth`

```yaml
auth:
  enabled: true
  session_timeout_minutes: 30
```

#### `firewall` — Windows Firewall awareness

```yaml
firewall:
  check_on_start: true        # warn at startup and watch every 5 min while running
  revert_timeout_minutes: 10  # auto-revert window after enabling (0 = off)
```

`check_on_start` controls the warnings and alerts described under
[Health](#health-health), both at startup and the periodic check while running; `revert_timeout_minutes` is how long you have to
confirm that access still works after switching the firewall on before LockWall
switches it back off. Set it to `0` only if you have out-of-band access to the
server (console, IPMI, hypervisor) — it removes your safety net.

#### `update` — automatic updates

```yaml
update:
  check_enabled: false        # look for new releases (two small HTTPS requests / 10 min)
  auto_install: false         # install them without asking (needs check_enabled)
  channel: stable             # stable | beta — beta servers get releases first
  manifest_url: ""            # empty = LockWall releases on GitHub; set for an internal mirror
  check_interval_minutes: 10
```

Everything is off by default. `manifest_url` lets a corporate network serve the
same signed files from an internal HTTPS server — the signature is verified either
way, so the mirror is only a transport. See [Updates](#updates-about-page-settings--updates).

#### `owa_protection` / `sql_protection` / `ssh_protection`

```yaml
owa_protection:
  enabled: false   # Enable only on servers with OWA

sql_protection:
  enabled: false   # Enable only on servers with SQL Server

ssh_protection:
  enabled: false   # Enable only on servers with Windows OpenSSH Server
```

> **SSH note:** attempts are read from the **OpenSSH/Operational** event log:
> `Failed password for … from IP port …` and, since 2.6.4, `Invalid user … from IP
> port …`. Scanners usually present a username and drop the connection before
> sending any password, so sshd never writes a *Failed password* line for them —
> without the second pattern they were invisible. The Security log (Event 4625) is
> not used for SSH — sshd does not report the client IP there.

⚠️ Changes to these require **service restart**.

> **SQL Server note (2.7.3):** when LockWall finds a running SQL Server service (`MSSQLSERVER` or `MSSQL$<instance>`)
> while `sql_protection` is off, it says so — a line in the log, a banner on every page and one alert — because a
> password attack on SQL Server goes unseen without it.

> **SQL Server in any language (2.8.0):** SQL Server writes the client address of a failed logon (event 18456) as
> `[CLIENT: address]`, but translates the word *CLIENT* into the language of the instance. Before 2.8.0 LockWall
> looked for the English word only, so on a SQL Server installed in another language SQL protection counted nothing.
> 2.8.0 reads the address whatever the word is. If a failed SQL logon ever arrives without an address LockWall can
> read, it writes a warning to the log at most once an hour instead of skipping it silently.

> **Bait accounts (3.2.0):** nobody outside has a reason to log in to SQL Server as `sa`. A failed SQL Server login
> under one of the names in `detection.sql_bait_accounts` (`[sa]` by default; *Settings → SQL Server Protection →
> Bait accounts*) from an external address is blocked at the first attempt, for the usual block duration, and the
> block is marked BAIT. Your own networks (private ranges) and the whitelist are not affected: an application of
> yours with an old `sa` password still meets the ordinary limit. An empty list turns this off. Why: attacks on `sa`
> come from hundreds of addresses, each trying so rarely that it stays under both the regular limit and the slow
> brute-force limit.

#### `adfs_protection` (3.0.0)

```yaml
adfs_protection:
  enabled:         # empty: on where AD FS is installed (service adfssrv), off elsewhere

detection:
  adfs:            # optional overrides, like the other sources
    max_attempts: 5
    block_duration_minutes: 10080
```

Left out or empty, the protection is on where AD FS is installed and off elsewhere; `true` or
`false` decides regardless of the server. See [AD FS protection](#ad-fs-protection-300).
Requires **service restart**.

#### `defender`

```yaml
defender:
  enabled: true    # Report Defender detections and protection switches (2.7.3)
```

What Microsoft Defender finds, and when its protection is switched off, goes to the same
Telegram/Email channels — see
[Microsoft Defender](#microsoft-defender-what-it-finds-and-when-it-is-switched-off) under
the Health page. On by default; harmless on a server with another antivirus. Requires
**service restart**.

### Secrets in config.yaml (2.9.2)

The Telegram bot token, the SMTP password and the ipinfo.io token are stored in
`config.yaml` encrypted with a key of this computer (Windows DPAPI):

```yaml
notifications:
  telegram:
    bot_token: "dpapi:AQAAANCMnd8BFdERjHoAwE/Cl+s..."
```

- **Enter them as before**, in Settings or as plain text in `config.yaml`. LockWall
  encrypts them once the service has been running for 10 minutes, so that an automatic
  rollback to the previous version still finds them readable. Saving Settings on a
  server that has been running longer encrypts them at once.
- **A copy of `config.yaml` is useless on another computer**: in a backup, on a USB
  stick, in a repository. Copy a config to a new server without its secrets and enter
  them there. A secret encrypted on another computer reads as empty: the log says so
  once and Settings asks to enter it again. While Telegram or email is on with such a
  secret, a red banner on every page says that its alerts are not sent; the same when
  Telegram is on without a bot token or chat ID.
- **Settings never shows them.** The field stays empty with a note that a value is
  saved; leave it empty to keep the saved value, type a new one to replace it, or tick
  **Remove the saved …** to delete it. Send Test uses the saved value when the field is
  empty.
- **What it does not do:** an administrator of this server can still recover them,
  because the service has to use them. The protection is against copies of the file;
  the folder itself is readable only by Administrators and SYSTEM.
- **Downgrading** to a version older than 2.9.2 after the secrets were encrypted: enter
  the token and the password again in Settings.

---

## Notifications

### Telegram

#### Step 1: Create Bot
1. Find **@BotFather** in Telegram
2. Use `/newbot`
3. Enter name (e.g., `LockWall Server1`)
4. Get **Bot Token** (e.g., `123456:ABC-DEF...`)

#### Step 2: Get chat_id
1. Create group/channel, add bot
2. Send any message
3. Open `https://api.telegram.org/bot<TOKEN>/getUpdates`
4. Find `"chat":{"id":-100...}`

#### Step 3: Configure in LockWall

**Settings** → **Notifications** → **Telegram**:
- Bot Token, Chat ID, enable toggle
- **Send Test** to verify

A group works as well as a private chat: add the bot to the group and use the group's
Chat ID, with its minus sign (a supergroup's ID starts with `-100`).

#### Finding alerts in Telegram

Every message starts with an icon that tells its type, so a busy chat can be searched by it
(Telegram search finds emoji). Each icon belongs to one type only:

| Icon | Messages |
|---|---|
| ⛔ | An attacker was blocked: RDP, OWA, SQL Server, SSH or AD FS. Inside, 🎯 marks a password spray, 🐢 a slow brute force, 🔍 accounts that do not exist, 👤 an unfamiliar address, 🔄 a repeat offender, 🌐 a whole subnet |
| 🔓 | A successful logon from an address that had just failed several times: the password may have been guessed |
| 🧱 | Windows Firewall: switched off, back on, inbound connections allowed by default |
| 🦠 | Microsoft Defender: a detection, protection switched off or weakened |
| 📜 | The Security log or logon auditing: LockWall cannot see RDP, OWA or AD FS attacks |
| 👤 | AD FS accounts: locked out, an expired password or account, a failure reason LockWall does not recognise |
| 🔌 | AD FS cannot reach the domain, and when it can again |
| 🔁 | A whitelisted address keeps failing to log on |
| 💾 | SQL Server is running, but SQL protection is off |
| 🔧 | LockWall itself: the protection engine does not start, the database was unreadable |
| 📦 | Automatic updates: installed, rolled back, refused |
| 📊 | The summary, every week or every day |
| 🧪 | A test message from Settings |

Service alerts carry a second icon for how serious they are: 🚨 needs action now,
⚠️ a warning, ✅ back to normal.

Critical alerts (3.0.0) start with a red stripe 🟥🟥🟥🟥🟥 as their first line, so they stand out
in a busy chat and in the notification preview. Critical means someone has to look at the server
today: LockWall is down or its engine does not start, Windows Firewall is off or lets inbound
connections in on the profile in use, a block that could not be written to a firewall rule
(3.1.0), LockWall cannot see attacks (the Security log, failed-logon
auditing, AD FS auditing), a successful logon after failed attempts, a threat found by Microsoft
Defender, Defender switched off or its log cleared, AD FS that cannot reach the domain. No other
message uses 🟥, so searching the chat for it lists every critical alert. In email the subject
starts with the same stripe and the message with a red CRITICAL bar.

An alert that could not go out because the network was down is sent later and starts with ⏱ and
the time it could not be sent — see [Alerts that could not be sent](#alerts-that-could-not-be-sent-300).

Every message ends with the server it came from, name and public address together: `Server: SERVER01
(203.0.113.5)`. Searching the chat for the address finds everything that server has sent. See [Server
Label and Public IP](#server-label-and-public-ip).

#### Summary (2.9.0, own settings 3.0.0)

Once a week or every day, at the time you choose, LockWall sends a summary 📊: how many addresses
were blocked and by which service, how many failed logons it saw, the busiest addresses, how many
are blocked right now, and whether the firewall, the Security log and logon auditing are healthy.
On an AD FS server it also says how many AD FS sign-in failures were counted as attacks, how many
were not, and how many used an unknown user name. On a quiet server it is also the proof that the
service is alive and the channel works: when the summary of a server does not come, look at that
server. If the service was down at the time, the summary comes at its first check after. A period
already reported is not reported again: after an update that moved the time, or when you move the
time on the day of the summary, the next one comes at the next regular time (since 3.0.0).

**Settings → General → Summary**: on or off, *Every week* or *Every day*, the day of the week and
the time, all in server time. By default it comes every Monday at 11:00; before 3.0.0 it came
every Monday at 09:00, with nothing to choose.

```yaml
notifications:
  summary:
    enabled: true
    frequency: weekly   # weekly or daily
    day: monday         # for weekly
    time: "11:00"
```

`notifications.weekly_digest: false`, the switch of earlier versions, still turns the summary off.

### Alerts that could not be sent (3.0.0)

When an alert cannot go out because the network or DNS is down, LockWall keeps it in
`data\notify_outbox.json` for up to 24 hours and sends it, oldest first, as soon as the network is
back. The message starts with ⏱ and the time it could not be sent. A wrong bot token, chat or SMTP
password is not retried: fix the settings and press **Send Test**. The file holds only the message
texts, no tokens or passwords. The test message from Settings is never delayed: it shows the error
right away. Since 3.2.0 the file is written to disk before it replaces the old one, and if it
cannot be read, for example after an unclean shutdown, LockWall sets it aside as
`notify_outbox.json.unreadable-<date>`, says so once in the log and starts an empty queue.

Telegram accepts only about twenty messages a minute in one group, so when many servers update at the
same time it tells some of them to wait. Since 3.4.3 the updater keeps its message in
`data\notify_outbox_update.json`, waits as long as it was told and tries again for up to 15 minutes.
Whatever is still there after that is sent by the service.

The alert that the protection engine is not starting waits in `data\notify_outbox_engine.json`. The
service sends it again after every failed start of the engine and drops it once the engine is running.
If the alert did go out, **LockWall protection engine is running again** follows and says how long the
server had been without it.

### Email

**Settings** → **Notifications** → **Email**:
- SMTP Server (e.g., `smtp.gmail.com`)
- Port: `587`, Use TLS: ✅ (STARTTLS). Port `465` means SMTPS — TLS from the first byte
- Username/Password
- From / To addresses

⚠️ For Gmail, use **App Passwords**, not main account password.

Since 2.7.1 LockWall **verifies the mail server's certificate**, through the Windows
certificate store, as it already did for Telegram. A server with a self-signed
certificate fails with `CERTIFICATE_VERIFY_FAILED`: install its CA certificate on
this machine, or — if you accept that anyone between this server and the mail
server could read the SMTP password — switch verification off in `config.yaml`:

```yaml
notifications:
  email:
    insecure_ssl: true
```

### Server Label and Public IP

Every notification names the server it came from, and since 2.8.4 its public address as
well: `Server: PROD-EU-1 (203.0.113.5)`, in the email subject too. For multi-server setups:
```yaml
general:
  server_label: "PROD-EU-1"
  public_ip: ""
```

- `server_label` — the name; empty means the hostname.
- `public_ip` — empty (default): while Telegram or Email notifications are on, LockWall looks
  the address up itself (`api.ipify.org` over HTTPS, once an hour; only the request itself
  leaves the server, never an attacker's address). With notifications off it asks nothing
  (2.8.4 asked anyway; fixed in 2.8.5).
  Type the address if this server is reached through another one (NAT, a second provider).
  `off` leaves the address out and stops the lookup. A message never waits for it: until the address is
  known, the name goes alone.

---

## GeoIP

LockWall can geolocate attacker IPs. Pick the provider in **Settings → GeoIP**
(config key `geoip.mode`).

> **Default is `off`** — the safest, legally cleanest starting point. Enable a
> provider only when you actually want country/city/ASN enrichment.

> **GeoIP data is approximate.** Country, city and ASN can be wrong on mobile
> networks, VPNs, proxies and shared hosts. Treat GeoIP as context, not as a
> security decision on its own.

### Off Mode (`off`, default)

No geolocation lookups, nothing sent out. Safest starting point.

### ipinfo.io Lite Mode (`ipinfo`)

Uses **ipinfo.io** over HTTPS with your free API token:
- ✅ **Free Lite tier allows commercial use** (with attribution) — no local database needed
- 🔑 Requires a free token — register at [ipinfo.io/signup](https://ipinfo.io/signup)
- 📎 **Attribution required**: LockWall automatically shows "IP data powered by IPinfo" in the footer
- ℹ️ Lite returns country + ASN (city-level needs a paid plan)
- ℹ️ Attacker IP is sent to ipinfo.io
- ℹ️ Without a token, GeoIP is **disabled** — it does **not** fall back to ip-api.com

### Local Mode (`local`, MaxMind GeoLite2)

- ✅ No rate limits, works offline, **free for commercial use**, sends no IPs to any third party
- 🔑 Requires **your own .mmdb file** — LockWall does NOT ship the MaxMind database
  (GeoLite redistribution requires a separate MaxMind license)
- ℹ️ If the `.mmdb` file is missing, GeoIP is **disabled** — it does **not** fall back to ip-api.com

#### Setup

1. Register: https://www.maxmind.com/en/geolite2/signup
2. Download `GeoLite2-City.mmdb`
3. Copy to: `C:\LockWall\data\GeoLite2-City.mmdb`
4. **Settings** → **GeoIP** → Mode: **Local** → **Test**

### ip-api.com Free Mode (`online`)

Uses **ip-api.com**:
- ✅ No setup required
- ❌ Limit: 45 requests/minute · HTTP only (no HTTPS on the free endpoint)
- ❌ Attacker IP is sent to ip-api.com
- ⚠️ **Personal / non-commercial environments only** — the free endpoint forbids
  commercial use ([ip-api.com/docs/legal](https://ip-api.com/docs/legal)). On a
  company server use **ipinfo.io Lite**, **Local MaxMind**, or **Off**.

---

## Detection Features

### 1. Brute-force

```yaml
detection:
  max_attempts: 5
  time_window_minutes: 10
```

5 attempts in 10 minutes → block.

### 2. Password Spray

Detects when one IP tries many different usernames (instead of many passwords for one user). Immediate block.

```yaml
spray_detection:
  enabled: true
  unique_usernames: 3
```

3 unique usernames from one IP → spray → permanent block.

### Slow brute force (2.8.1)

The regular rule needs 5 failed logons within 10 minutes. An attacker who keeps a slower pace never reaches
it: with one attempt every half an hour, every attempt counts as the first. The second rule looks at a long
window instead:

```yaml
detection:
  slow_bruteforce:
    enabled: true
    max_attempts: 20
    time_window_hours: 24
```

20 failed logons from one address within 24 hours → block. RDP, OWA, SQL and SSH attempts are
counted together. The block lasts as long as a regular brute-force block (per-source duration
or Progressive Blocking), the reason reads *Slow brute force*, the Blocked IPs page marks it
**SLOW** and the Telegram/email alert says *SLOW BRUTE FORCE*. Whitelisted addresses are never
blocked. The rule is on by default and can be tuned in Settings; it switches itself off if its
window is not longer than `time_window_minutes`.

### Accounts that do not exist (3.3.0)

A bot that guesses names slowly, one every ten or twenty minutes, stays below the regular
limit and the password spray rule. Only the slow brute force rule stops it, on the 20th
attempt within a day, and that block is temporary by default, so the bot comes back. Your own
people type their own name; a bot works through a list. So:

```yaml
detection:
  unknown_accounts:
    enabled: true
    max_attempts: 5
    unique_usernames: 5
    time_window_hours: 24
    block_duration_minutes: 0
```

An address outside your network that gets *no such account* (Windows answers `0xC0000064`)
**5 times within 24 hours** is blocked for good, whatever the names (3.3.4). So is any address that
tried 5 different accounts that do not exist within 24 hours (3.3.0). Names are compared without
letter case, as Windows does.

The count of failures is new in 3.3.4. A bot may try fewer names than the rule of different names
needs, or a single one such as `test`. Nobody can log on under a name that does not exist, yet
before 3.3.4 only the slow brute force rule stopped such a bot, on its 20th attempt, hours after it
started.

- A wrong password for an account that exists does not count here; the usual limits do.
- An address of your own private networks is judged by different names only, and is blocked for a
  day at most: an office PC with an old saved account should not lose the server.
- On a server with Exchange only different names count: Outlook and phones with old accounts look
  the same there.
- A user who connects from outside and types a wrong account name five times in a day is blocked too. Unblock
  the address on the Blocked IPs page: its count then starts anew, so one more mistake does not bring the
  block back.
- Whitelisted addresses are never blocked.

In Settings (Detection) the card **Accounts That Do Not Exist** has the switch for both, the
number of failures (0 leaves only the different names), the window and the block time;
`unique_usernames` is in `config.yaml` only. The alert says *ACCOUNTS THAT DO NOT EXIST* with 🔍.

### Unfamiliar addresses (3.4.0)

A bot that guesses the password of a real account slowly stays below every other rule: one attempt every half
an hour is slower than a usual Windows account lockout and slower than the limits of LockWall, and the slow
brute force rule stops it only on the 20th attempt. One thing tells such a bot from your own people: nobody
has ever logged on from its address. So:

- An outside address nobody has logged on from in **30 days** is blocked for good after
  **5 failed logons within 24 hours**, whatever the account.
- An address with a successful logon in those 30 days is known and keeps the regular limits.
- LockWall learns the known addresses from the Security log when it starts (30 days back, or as
  far as the log goes), then from every successful logon. Until it has read the log, and while
  Windows does not record successful logons, the rule waits. The database keeps only the address
  and the time of its last logon; nothing leaves the server.
- RDP, other network logons and SSH count. SQL Server does not (it does not record successful
  logons by default), nor do AD FS and OWA, and the rule is off on a server with Exchange: people
  come there with phones, from addresses that change.
- Addresses of your own networks and whitelisted addresses are never affected.
- A user on mobile internet may get a new address every day, and to LockWall it is unfamiliar: five
  wrong passwords in a day from it block it. Unblock it on the Blocked IPs page: its count then
  starts anew. Whitelist an address that must never be blocked.

In Settings (Detection) the card **Unfamiliar Addresses** has the switch, the number of failures,
the window, the days that make an address known and the block time. The Blocked IPs page marks such
a block **UNFAMILIAR**, the alert says *UNFAMILIAR ADDRESS* with 👤.

### Subnet blocking (2.9.0)

Botnets often rent a whole /24 and try a few passwords from each of its addresses, each one staying
below the limit or getting blocked on its own. When **3 different addresses of one /24 are
blocked**, LockWall blocks the whole /24, for good since 3.3.3:

```yaml
detection:
  subnet_blocking:
    enabled: true
    min_addresses: 3
    window_minutes: 60
    permanent: true
    block_duration_minutes: 1440
```

**Since 3.3.1 every address of the /24 that is blocked now counts, however long ago it was
blocked**, and `window_minutes` (60) adds the addresses that were unblocked within that many
minutes. The addresses of a slow bot get blocked hours or days apart, so the old 60-minute
window never filled up. (In the beta 3.3.0 the blocks in force counted only with
`window_minutes: 0`, while Save in Settings writes 60.) When the service starts, LockWall blocks
every /24 where enough addresses are blocked already and sends one summary instead of an alert
per subnet; that can be dozens of subnets at once. And when the block of a subnet ends while its
addresses are still blocked (a subnet blocked for a term before 3.3.3, or with `permanent:
false`), the subnet is blocked again at once: for good since 3.3.3. Since 3.3.2 that also comes
as one summary, *N subnets blocked again*, with the new term of each subnet: the subnets blocked
at start end their term in the same minute. Both summaries say how many blocked addresses block
a subnet (`min_addresses`) and for how long each subnet is blocked.

Only public IPv4 is aggregated. Private ranges, CGNAT and IPv6 are never blocked as a subnet, and neither is a /24 that
overlaps the whitelist or holds this server's own public address. The block appears on the Blocked IPs page as
`x.y.z.0/24`, and the alert says *DISTRIBUTED* with 🌐. **For good since 3.3.3** (`permanent: true`): a rented /24 that
attacked comes back, and after a one-day block the bot would return as soon as the temporary blocks of its addresses
ended. Mobile operators hand out addresses from shared pools and your own people may sit in the same /24: a whitelisted
address keeps its subnet safe, and a subnet can be unblocked on the Blocked IPs page.

With `permanent: false` a subnet is blocked for `block_duration_minutes` (a day), and a subnet
that comes back is blocked longer each time, the way single addresses are (since 2.9.6, only
with Progressive Blocking on, which is off by default): the next longer step of the Progressive Blocking ladder. With the
default ladder of an hour, a day, a week and permanently, a subnet gets a day, then a week, then
a permanent block; the alert shows the strike with 🔄. The buttons on the Blocked IPs page work for
a subnet as for an address (before 2.9.6 they led to *Not Found*).

### Successful logon after failed attempts (2.9.0)

The worst outcome of brute force is a guessed password: on the third attempt, before the
block, or by a slow attacker. LockWall now watches successful network logons too (Security
event 4624 for RDP and OWA, `Accepted …` from OpenSSH) and raises an alert 🔓 when an address
logs on successfully after **3 or more failed logons within the last 60 minutes**:

```yaml
detection:
  success_after_failures:
    enabled: true
    min_failures: 3
    window_minutes: 60
```

The alert names the account, the address, the service and the user names that were tried, and
says what to do: sign the session out, change the password, block the address. Nothing is
blocked automatically, because it may be your own user who mistyped the password twice. Each
logon is reported once (an RDP logon with NLA writes two 4624 records). Whitelisted addresses
are not reported. SQL Server writes successful logons only when its login auditing is set to
*Both failed and successful logins*, so SQL is not covered.

### AD FS protection (3.0.0)

On a server with **AD FS** (Active Directory Federation Services) LockWall protects the AD FS
sign-in page and its WS-Trust endpoints from password guessing. Nothing is needed on other
servers: the protection works only where the AD FS service (`adfssrv`) exists.

When `config.yaml` has no `adfs_protection` setting (a config from a version before 3.0.0, or a
fresh install), the protection is on where AD FS is installed and off elsewhere, and Settings shows
it so. `adfs_protection.enabled: true` or `false` decides regardless of the server.

**What LockWall reads**

| Event | Log | What it is |
|---|---|---|
| 411 (provider *AD FS Auditing*) | Security | A failed user name and password check: user, reason, client address |
| 1202 | Security | A successful password check: user and address |
| 364 | AD FS/Admin | A sign-in AD FS rejects with a bare *System error*, without the user or the address: seen for unknown user names while AD FS Extranet Lockout is on. LockWall only counts these. With Extranet Lockout off, an unknown user name arrives as an ordinary 411 with the address and counts toward a block |

AD FS writes these only when Windows audits **Application Generated** events and AD FS itself
logs failure and success audits — see *Auditing* below.

**Only password failures count as an attack.** AD FS rejects a sign-in for many reasons, and
most of them are not an attacker:

| Reason AD FS gives | Counted | What LockWall does |
|---|---|---|
| The user name or password is incorrect | yes | counts it toward a block |
| The account is locked out | yes | counts it, and sends 👤 once an hour per account; an address this account signed in from during the last day is not counted: that is usually the user whose account someone else locked |
| The account is disabled | yes | counts it: nobody can sign in with it anyway |
| The password has expired or must be changed | no | Windows says this only to the **right** password: 👤 once a day per account, or 🔓 when the same outside address failed before, because then the password was probably guessed |
| The account has expired | no | 👤 once a day per account |
| AD FS cannot reach the domain | no | one 🔌 alert per outage and one when it ends |
| Anything else | no | a line in the log and one 👤 alert per new text |

Why: when AD FS loses its domain controllers, everybody's sign-in fails at once, and a protection that counts
every failure would block your own users within seconds. And a user with an expired password types the right
password again and again.

LockWall reads the reasons in the language of the server: it asks Windows how these messages are
worded on this computer, so AD FS in any language is understood.

**One person, three ways to write the user name.** `john`, `CONTOSO\john` and `john@contoso.com` count as one
user, so a person who tries all three is not taken for a password spray.

**Domain lockout threshold.** LockWall counts failures per address and blocks an address on its 5th
failure within 10 minutes (`detection.max_attempts`, `detection.time_window_minutes`), attempts at an
already locked account included. Active Directory counts failures per account and locks the account at its
own threshold (Default Domain Policy → Account Lockout Policy). We recommend a domain threshold about twice
LockWall's, for example **10 invalid attempts, a 15-minute lockout and a 15-minute counter reset**, the value
Microsoft security baselines used for years. Then LockWall blocks a single attacker at full speed before the
account locks, with room for the attempts that arrive while the firewall rule is being added, and the domain
lockout still stops an attack spread over many addresses, each staying below LockWall's limit. An attacker
who pauses a few minutes between tries is another matter: LockWall never sees 5 failures within 10 minutes,
while the domain keeps counting until a pause longer than its counter reset. Then the domain locks the
account first, and LockWall blocks the address later as a [slow brute force](#slow-brute-force-281). The
same holds for RDP and OWA with domain accounts.

A domain threshold at LockWall's or lower, such as 3 in the Windows Server 2025 security baseline or 5 or
fewer in the CIS benchmark, gives each account fewer guesses. But then one attacker can lock an account
before LockWall blocks the address, and the user cannot sign in until the lockout ends; LockWall still
blocks the address, so the attacker cannot go on through your user list. Also weigh the services that check
domain passwords without LockWall in front of them, such as a VPN: for them the domain threshold is the only
limit.

**Web Application Proxy.** Behind a proxy, AD FS sees the proxy's address on every connection.
LockWall never blocks the proxy (it learns its address from event 1202). Behind a proxy it counts
and alerts, but a block on the AD FS server stops nobody: block on the proxy itself.

**Auditing.** Every five minutes LockWall checks that Windows audits Application Generated success
and failure. Failures not audited means LockWall cannot see attacks on AD FS: a red banner and an
alert 📜. Successes not audited: an amber banner, because the alert about a successful sign-in after
failed attempts stays silent. LockWall does not change the audit policy on its own: use the button
on the Health page or `lockwall.exe enable-adfs-audit`. AD FS itself must log the audits too:
`(Get-AdfsProperties).LogLevel` must contain `FailureAudits` and `SuccessAudits`. The service does
not run PowerShell to check this; the Health page shows when the last events 411 and 1202 came.

**Where to see it.** The Health page has an AD FS card with the failure reasons of today and the
last 7 days, and whether each counts as an attack. The dashboard lists AD FS protection, the weekly
summary has an AD FS line, and `lockwall.exe adfs-status` shows the same on the server.

### Whitelisted addresses that keep failing (3.0.0)

A whitelisted address is never blocked, whatever it does. But a whitelisted machine that fails to
log on 50 times in 10 minutes is almost always a program with an old password — a service, a
scheduled task, a mapped drive — and it keeps locking the account. LockWall now says so: an alert 🔁
once an hour per address, with the user names it tried. Nothing is blocked. Such a program can keep
trying day and night without anyone knowing. Thresholds:
[`whitelist_flood`](#whitelist_flood-300-inside-detection).

### Failed logons LockWall does not count (3.2.0)

Not every failed logon in the Security log reaches the count:
- a failure whose logon type is not in `detection.logon_types` is skipped;
- a failure without a client address is skipped, because there is nothing to block (POP3 and SMTP
  failures often carry no address);
- a failure is skipped when its protection is off.

Before 3.2.0 all of this went to the debug log only. A server could look quiet while failed logons
went past uncounted. The Health page now has a *Failed logons* check. It lists the logon types
LockWall listens to and, for the last 24 hours, how many failures were not counted, why, and from
how many addresses. Every six hours the service log gets the same summary. Nothing here blocks
anyone: it shows what LockWall does not see, so that you can decide.

The counts live in the memory of the service: after a restart, an update included, they
start again. Until a day has passed, the banner and the Health page say since when they
count, for example "LockWall has been counting them since 18:12: none yet".

### Failed logons that are not a password attack (3.2.0)

Windows writes down why a logon failed, and LockWall now reads the reason. It does not
count a failure where the password was right but a rule refused the logon, or where the
domain itself failed:
- the password has expired or must be changed, or the account has expired;
- the logon came outside the allowed hours, from a computer the account may not use, with
  a logon type the account may not use, or was stopped by the authentication firewall;
- no domain controller was available, the Netlogon service was not running, or the clocks
  of the server and the domain controller differed too much.

So a user of yours whose password has just expired is no longer blocked. Such failures go
to the log, once an hour per address and reason, and to the *Failed logons* check on the
Health page. A wrong password, an account that does not exist, a disabled account and a
locked-out account count as before.

### A device that keeps failing with an old account (3.2.0, Exchange servers)

A computer or a phone with a saved account that was removed or disabled keeps trying it, often in bursts:
Outlook, a mail app on a phone, a mapped drive. The usual limit would block it at once, and with it every
computer behind the same address.

This applies only on a server where Exchange Server is installed: that is where such devices are, and the
startup log says so. On other servers the usual count applies, because bots that try one name over RDP,
`Administrator` or `admin` for example, look the same.

On an Exchange server, when every failure from an address is under one account, and Windows
says that the account does not exist or is disabled, LockWall does not block the address:
nothing can be guessed that way. The failures are still recorded. After an hour of this, a 💻 warning names the
address, the computer and the account, once a day. For a disabled account, when Windows says
the logon data was right, the warning adds that the device has the account's password and
would log on if the account were enabled again. As soon as the address tries another account
or a wrong password, the usual count applies, with every failure it made. Trying many names
that do not exist is still blocked.

### Microsoft 365 is never blocked on an Exchange server (3.2.0)

In a hybrid setup Exchange Online connects to your Exchange server itself, for calendars, mailbox moves and
mail. When an account it uses is disabled or gets a new password, its failures pile up, and LockWall would
block Microsoft 365 and break the hybrid setup.

When Exchange Server is installed on the server, LockWall never blocks the addresses of
Exchange Online, and never blocks a /24 that touches them. The addresses come from Microsoft's
published list for Exchange, the version of 30 November 2026. Failures from these addresses
are still counted on the dashboard and in Analytics. A burst over the
[`whitelist_flood`](#whitelist_flood-300-inside-detection) limit (50 failures in 10 minutes by
default) sends a 🔁 warning that names Microsoft 365. When it comes, check the hybrid setup
and the migration batches in Microsoft 365: a batch nobody set up can be someone trying
passwords against your server. A logon after failures from such an address raises no alert.
The Health page and the service log say when this protection is on.

### Open connections are cut on a block (3.0.0)

A Windows Firewall rule stops new connections and leaves the open ones alone. HTTPS keeps a
connection open between requests, so a blocked attacker could still send a few more passwords over
it: on AD FS, for up to 30 seconds. After a block LockWall now cuts the open TCP connections of the
address or subnet. Windows allows this for IPv4 only; IPv6 connections end on their own.

### Your own network is blocked for a day at most (3.0.0)

Add your own network to the whitelist and it is never blocked. But a whitelist can be shortened, or
replaced by a config copied from another server, and then a computer of your own with an old saved
password (a mapped drive, a printer, a scheduled task) gets blocked like an attacker. With the
block duration set to permanent, it would stay blocked until somebody noticed.

So an address of your own network is blocked automatically for **24 hours at most**, however
long the block for other addresses is, Progressive Blocking steps included. After a day the block
lifts by itself; if the computer still uses the old password, it is blocked again after the usual
number of failures, and the alert comes again, a reminder to fix it. Outside addresses are blocked
as configured.

Your own network means the private ranges `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`,
link-local `169.254.0.0/16` and loopback, and for IPv6 `fc00::/7`, `fe80::/10` and `::1`. CGNAT
addresses (`100.64.0.0/10`) are not included: they belong to other customers of your provider.

The limit is set in **Settings → Detection Settings → Local Addresses: Block for at Most**:
24 hours by default, or *No limit* to block your own addresses like any other
([`local_addresses`](#local_addresses-300-inside-detection)). It applies to automatic blocks
only: a manual block and **Make Permanent** on the Blocked IPs page last as long as you choose.
The alert shows such a block as *24 hours (local address)*, and its reason on the Blocked IPs
page ends with *Local address: blocked for 24 h at most*. A whole /24 of your own network is never
blocked: [subnet blocking](#subnet-blocking-290) covers public addresses only.

### 3. Progressive Blocking

```yaml
progressive_blocking:
  enabled: true
  levels: [60, 1440, 10080, 0]
```

| Strike | Duration |
|--------|----------|
| 1st | 1 hour |
| 2nd | 24 hours |
| 3rd | 7 days |
| 4th+ | Permanent |

Shown as **Strikes** badges in UI.

### 4. Per-source Policies

```yaml
detection:
  counter_mode: separate
  rdp:
    max_attempts: 5
    block_duration_minutes: 10080
  owa:
    max_attempts: 10            # OWA more lenient
  sql:
    max_attempts: 3             # SQL stricter
    block_duration_minutes: 0
  adfs:
    max_attempts: 5             # AD FS (3.0.0): only password failures count
```

A source without its own value uses the global one. In Settings this is an empty field in the source's
card (*… Detection Overrides*); in `config.yaml`, a missing key or an empty value (`max_attempts:` or
`null`). `block_duration_minutes: 0` blocks permanently. Before 3.0.0, a 0 showed as an empty field
and the next Save removed it, an empty `max_attempts` stopped the source from blocking anything, and an
empty `block_duration_minutes` blocked permanently.

---

## Firewall Rules

LockWall uses **6 grouped Windows Firewall rules** by duration category:

| Rule | Duration |
|------|----------|
| `LOCKWALL_BLOCK_30M` | 30 minutes |
| `LOCKWALL_BLOCK_1H` | 1 hour |
| `LOCKWALL_BLOCK_6H` | 6 hours |
| `LOCKWALL_BLOCK_24H` | 24 hours |
| `LOCKWALL_BLOCK_7D` | 7 days |
| `LOCKWALL_BLOCK_PERMANENT` | Forever |

All blocked IPs are stored in `remoteip=...` field (comma-separated). This allows blocking thousands of IPs without thousands of rules.

### View rules

```powershell
netsh advfirewall firewall show rule name=all | findstr LOCKWALL_BLOCK
netsh advfirewall firewall show rule name=LOCKWALL_BLOCK_7D
```

---

## CSV Export

| Source | Where | Contents |
|--------|-------|----------|
| Blocked IPs | `Blocked IPs` → **Export CSV** | IP, country, attempts, time |
| Audit Log | `Audit` → **Export CSV** | User actions |
| Login Attempts | API: `/api/export/attempts` (Admin token) | All login attempts |

CSV uses **UTF-8 with BOM** for Excel compatibility.

---

## API Tokens

LockWall provides REST API for integrations (SIEM, scripts, monitoring).

### Generate Token

1. Login as **admin**
2. **Users** → **API Tokens** → **Generate Token**
3. Enter name (e.g., `splunk-integration`)
4. Select role
5. ⚠️ **Copy token** — shown **only once!**

### Use Token

Pass the token in **either** header — `Authorization: Bearer …` or `X-API-Key: …`.

**PowerShell** (the usual choice on Windows Server):

```powershell
$h = @{ Authorization = "Bearer YOUR_TOKEN" }

# System diagnostics
Invoke-RestMethod -Uri "http://127.0.0.1:8880/api/health" -Headers $h

# Top attacker countries for the last 24 hours
Invoke-RestMethod -Uri "http://127.0.0.1:8880/api/stats/countries?hours=24" -Headers $h |
    Select-Object -ExpandProperty countries

# CSV export -> file (admin token required)
Invoke-WebRequest -Uri "http://127.0.0.1:8880/api/export/blocks" -Headers $h -OutFile blocks.csv
```

**curl:**

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" http://127.0.0.1:8880/api/health
curl -H "X-API-Key: YOUR_TOKEN"            http://127.0.0.1:8880/api/stats
```

### Available Endpoints

A **Viewer** token can read; an **Admin** token can also export data and perform
administrative actions.

| Method | Endpoint | Role | Returns |
|--------|----------|------|---------|
| GET | `/api/health` | Viewer | Diagnostics: database, firewall, disk, service, uptime |
| GET | `/api/stats` | Viewer | Dashboard counters (blocks, attempts) |
| GET | `/api/activity` | Viewer | Recent events |
| GET | `/api/logs` | Viewer | Application log — `limit`, `level`, `search` |
| GET | `/api/stats/hourly` | Viewer | Attempts per hour — `hours` (default 24) |
| GET | `/api/stats/daily` | Viewer | Activity per day — `days` (default 7) |
| GET | `/api/stats/countries` | Viewer | Top attacker countries — `hours` (default 24) |
| GET | `/api/firewall/status` | Viewer | Windows Firewall state + pre-flight report |
| GET | `/api/audit` | **Admin** | Audit log (JSON) |
| GET | `/api/export/blocks` | **Admin** | CSV: blocked IPs |
| GET | `/api/export/audit` | **Admin** | CSV: audit log |
| GET | `/api/export/attempts` | **Admin** | CSV: login attempts |
| POST | `/api/firewall/enable` | **Admin** | Enable Windows Firewall (`confirm=yes`) |
| POST | `/api/firewall/confirm` | **Admin** | Confirm access after enabling |
| POST | `/api/notifications/test` | **Admin** | Send a test notification |
| POST | `/api/geoip/test` | **Admin** | Test a GeoIP lookup |
| POST | `/api/tokens/create` | **Admin** | Create an API token |
| POST | `/api/tokens/<id>/revoke` | **Admin** | Revoke an API token |

### Errors

| Situation | Response |
|-----------|----------|
| Token missing, invalid, or revoked | `401` `{"error": "Invalid or expired API token"}` |
| Viewer token on an Admin endpoint | `403` `{"error": "Admin privileges required"}` |

API requests always get JSON errors — they are never redirected to the login page.

### Not available via API (yet)

**Blocking and unblocking IPs cannot be automated through the API.** Those actions
(`/blocks/add`, `/blocks/<ip>/unblock`, changing a block's duration) are browser
form posts protected by a session and a CSRF token, not API endpoints. Script-driven
blocking is planned together with the versioned `/api/v1` (see *API Status* below).

### Revoke

**Users** → **API Tokens** → **Revoke**.

### Security

- Stored as **SHA256 hash** (raw token never saved)
- Logged in Audit Log on creation/revocation
- `last_used` updated on each use
- Use **HTTPS** in production!

### API Status

LockWall exposes **JSON endpoints** used by the web UI and basic automation
(stats, health, logs, CSV export — see above). These are available in the current
release and authenticate via session **or** API token.

A **fully documented, versioned public REST API** (`/api/v1/…`) is planned for a future
release. Until those endpoints are officially documented and marked stable, **endpoint
compatibility between releases is not guaranteed** — pin to a LockWall version if you
automate against the current endpoints.

---

## Whitelist

Whitelist = IPs/subnets that will **never** be blocked.

```yaml
whitelist:
  - 127.0.0.1
  - "::1"
  - 192.168.0.0/16
  - 10.0.0.0/8
  - 203.0.113.5
```

✅ **Always add**:
- `127.0.0.1` and `::1`
- Local network
- Corporate VPN
- Office IP
- Public IP you administer from

⚠️ Without whitelist, you can lock yourself out!

Since 2.9.0 the list in Settings is the list that works: saving it takes effect at once, and an
address you remove is no longer protected. Before 2.9.0 a removed address stayed whitelisted
until the database was edited by hand. On the first start of 2.9.1, entries that only the
database had are added to `config.yaml` and shown in Settings, with a warning in the log, so the
upgrade itself never takes protection away; remove them in Settings if they are not needed.
IPv6 addresses and subnets are accepted too (`2001:db8::/32`).

Since 3.2.0 every row is checked. An entry that is not an address or a network used to be kept
and silently match nothing, for example an address with a port (`192.168.1.10:3389`) or an
address with its last number missing (`192.168.1.`). And `192.168.1.0/16` was read as
`192.168.0.0/16`, 65,536 addresses, where the writer most likely meant one network of 256.
Settings now refuses to save such a row, saves nothing else either, and says which row it is and
how to write it; a row already in `config.yaml` is marked in red on the Settings page, an amber
banner on every page names it, and the service log warns about it at start. LockWall never
rewrites a row by itself. An address with the mask of its own network, such as `192.168.1.5/24`,
is fine: it means `192.168.1.0/24`.

---

## Logs and Diagnostics

- **Application log**: `C:\LockWall\logs\lockwall.log`
- **Rotation**: 10 MB max, 5 backups
- **UI**: `Logs` page

```yaml
logging:
  level: INFO  # DEBUG | INFO | WARNING | ERROR
```

---

## Troubleshooting

### Service won't start
1. Check logs: `C:\LockWall\logs\lockwall.log`
2. Check Event Viewer → Application → Source: `LockWall`
3. Run as **Administrator**
4. Check audit policy: `auditpol /get /subcategory:"Logon"`

### Web UI not accessible
1. Service running? `lockwall.exe status`
2. Port 8880 free? `netstat -an | findstr 8880`
3. Try different browser

### No blocks happening
1. Audit logon **must be enabled**
2. Windows **must be writing the Security log** — `lockwall.exe security-log-status`
   or the Health page; see
   [If Windows stops writing the Security log](#if-windows-stops-writing-the-security-log)
3. Check whitelist
4. Check `max_attempts` and `time_window_minutes`
5. Check logs for errors

### Attacks are detected, but the attackers keep coming

The dashboard fills up, notifications arrive, IPs appear as blocked — and yet the
same addresses keep trying. Almost always this means **Windows Firewall is
switched off**: LockWall's rules exist but Windows never enforces them.

Check with `lockwall.exe firewall-status` or open the **Health** page — the state
is shown there, along with a button to turn the firewall on safely. See
[If Windows Firewall is switched off](#if-windows-firewall-is-switched-off).

Since 2.5.1 LockWall also tells you when this happens: an alert goes to
Telegram/Email within ten seconds (2.7.3; five minutes before that) of the firewall
being switched off.

### The web interface returns "Internal Server Error"

Fixed. Versions before 2.4.0 unpacked themselves into a temporary folder on every
start, and Windows cleans such folders up periodically — even while the service is
running — taking the web interface's files with it. Protection kept working
throughout; only the web interface was affected, and restarting the service was
the workaround.

Since 2.4.0 LockWall does not unpack anything: the program files sit next to
`lockwall.exe` and are loaded directly, so there is nothing left to clean up
behind its back.

### The installer says files are in use

Expected, and safe to accept. The running LockWall service holds its own program
files open, so Windows Installer offers to close it. Choose **"Close the
applications and attempt to restart them"** — the installer stops the service,
replaces the files and starts it again. Blocked IPs stay blocked throughout: the
rules live in Windows Firewall, not inside LockWall.

The other option ("Do not close applications") also works but requires a reboot to
finish, and LockWall will not run until then.

### The update seems stuck with the progress bar full

Only when updating **from version 2.3.0**, and only once. That version hid its
console window but could still stop to ask what to do with the firewall rules —
a question nobody can see or answer, so the installer waits forever.

Open Task Manager and end the `lockwall.exe` process; the installation continues
on its own and nothing is lost. Updates from 2.4.0 onwards never ask anything.

### Setup of 3.2.0 or older hangs after a click on the black window

Setup up to 3.2.0 ran LockWall's service steps as console programs, and a black console
window appeared for a few seconds. A click on it put the console into selection mode,
which holds all output: `lockwall.exe` stopped at its first log line, and Setup waited
forever with the progress bar full. End the `lockwall.exe` process in Task Manager; Setup
reports an error and rolls back. Then run it again and leave the mouse alone until it
finishes.

From 3.2.1 these steps run without a console window. When 3.2.1 replaces an older version,
the older version is still removed by its own Setup, so its windows can flash once more:
do not click them.

### Setup "did not finish" the moment it starts

*"LockWall Setup did not finish"* (2.6.10 and later; from 3.1.0 the title names the
version, *"LockWall 3.1.0 Setup did not finish"*), or *"LockWall Setup Wizard ended
prematurely because of an error"* (earlier versions) — and it appears within a second of
pressing Install, usually on a server that has not been restarted for a long time.

This is not the package and not LockWall. In this state Windows Installer refuses some
installations outright: its verbose log shows the engine returning 1603 right after
`Grabbed execution mutex`, with no actions at all. Installers of other products can fail
in the same way, and restarting Windows fixes it. To confirm before rebooting, run the
installer with a log and look at the last server-side lines:

```
msiexec /i LockWall-Setup-x64.msi /l*v %USERPROFILE%\Desktop\lockwall-install.log
```

If automatic updates are on, LockWall runs the same installer itself; on such a
server the update fails the same way, the previous version keeps running, and the
outcome (`installer exit code 1603`) is reported to the log, the About page and
Telegram/Email — so a stuck server does not go unnoticed.

Whatever the cause, after a failed Setup check that the **LockWall** service is
running (`services.msc`, or `lockwall.exe status`). If it is not, run Setup again —
settings, database and blocked IPs are kept.

### No notifications
- **Telegram**: Bot Token correct? Chat ID has minus sign for groups?
- **Email**: SMTP correct? Gmail uses App Password! `CERTIFICATE_VERIFY_FAILED` means
  Windows does not trust the mail server's certificate — see [Email](#email)
- Click **Send Test**

### "OWA detection not working"
- `owa_protection.enabled: true` in config.yaml
- Restart service
- Add `8` to `logon_types` (for OWA Forms-Based Auth)

### Emergency admin password recovery

Use this **only** if you have lost access to **all** admin accounts.

> ⚠️ Editing the SQLite database directly can corrupt LockWall data if done wrong.
> **Always back up the database first.**

1. Stop the service:
   ```powershell
   lockwall.exe stop
   ```
2. **Back up the database:**
   ```powershell
   copy C:\LockWall\data\lockwall.db C:\LockWall\data\lockwall.db.bak
   ```
3. Open `C:\LockWall\data\lockwall.db` with [DB Browser for SQLite](https://sqlitebrowser.org/).
4. Delete the locked/lost admin user from the `users` table.
5. Start the service:
   ```powershell
   lockwall.exe start
   ```
6. Log in with the default `admin` / `lockwall` and **immediately change the password**.

---

## Security Recommendations

### 🔒 Mandatory

1. **Change default password** — don't keep `admin/lockwall`
2. **Whitelist your network** — avoid lockout
3. **Don't expose port 8880** — keep `host: 127.0.0.1`

### 🔐 What LockWall protects on its own

You do not need to configure any of this — it is applied at install time and
re-checked every time the service starts. It is described here so you know what
the permissions on `C:\LockWall` should look like, and are not surprised by them.

| Folder | Who has access | Why |
|--------|----------------|-----|
| `C:\LockWall` | SYSTEM and administrators can write; everyone else can only read | Otherwise any user of the machine could replace `lockwall.exe` or one of its libraries, and the service — which runs as SYSTEM — would execute their code at the next start |
| `config\`, `data\` | SYSTEM and administrators only | They hold the Telegram bot token and the SMTP password (encrypted for this computer since 2.9.2, see [Secrets in config.yaml](#secrets-in-configyaml-292)), the key used to sign web sessions, and the password and API-token hashes |
| `logs\` | readable by everyone | Deliberate: diagnostics should not require administrator rights, and there are no secrets in the logs |

Permissions that an administrator granted to specific accounts are left alone —
LockWall removes access for broad groups (*Users*, *Authenticated Users*,
*Everyone*), not for people you trusted on purpose.

LockWall changes permissions only of its own folder, the one with `lockwall.exe`,
and of its update copy in `C:\ProgramData\LockWall\update`. It never touches a
drive root, the Windows folder, Program Files, ProgramData itself, the Users
folder or a user profile: if its files end up in such a place, it writes an
error to the log and leaves the permissions as they are (since 3.0.1). Before
3.0.1, a fresh install on a computer with a folder named `config` in the root of
drive C: took the whole drive for its own folder and closed it to ordinary users.

> Anyone who can read `data\.secret_key` can forge a session cookie and enter the
> web interface as an administrator **without knowing any password**. If you copy
> the folder elsewhere — for a backup, to another server — keep it just as closed.

### 💡 Recommended

1. **HTTPS reverse proxy** (nginx, IIS, Caddy) for external access
2. **Backup `config.yaml`** and `data\lockwall.db`
3. **Multiple admins** (in case one forgets the password)
4. **Review the Audit Log regularly**
5. **Monitor the Health page**
6. **Keep LockWall updated**

### 🚨 Don't

- ❌ Don't run with `host: 0.0.0.0` without HTTPS
- ❌ Don't give Admin tokens when Viewer is enough
- ❌ Don't disable whitelist completely

---

## Before Production Checklist

Before enabling LockWall on a production server:

- [ ] Downloaded LockWall **only from official sources** (lockwall.app or GitHub Releases)
- [ ] **Verified the SHA-256 checksum** against the release page
- [ ] Changed the **default admin password**
- [ ] Added **admin, VPN and internal networks** to the whitelist
- [ ] Confirmed **Windows audit policy** is enabled (LockWall enables it automatically)
- [ ] Confirmed **Windows Firewall is ON** — without it LockWall detects attacks but
      blocks nothing (`lockwall.exe firewall-status`, or the Health page)
- [ ] Web UI is bound to **`127.0.0.1`** (or placed behind an HTTPS reverse proxy)
- [ ] Tested **Telegram or Email** notifications (if you use them)
- [ ] Selected a **GeoIP provider** or left GeoIP **Off**
- [ ] Backed up **`config.yaml`** and **`data\lockwall.db`**
- [ ] Confirmed an **alternative access method** to the server exists (in case of lockout)

---

## Privacy and Data Processing

LockWall is a **local-first** Windows Server security tool. By default it stores
operational security data **locally on the protected server**, including:

- attacker IP addresses;
- attempted usernames from Windows authentication events;
- timestamps and event source (RDP / OWA / SQL / SSH / AD FS);
- outside addresses from which somebody signed in successfully, with the time of the last sign-in
  (since 3.4.0). They let LockWall tell a familiar address from an unfamiliar one and are removed
  a year after the last sign-in;
- block / unblock history and audit-log records;
- the accounts of the LockWall web interface, with a hash of each password;
- application logs and configuration values. The Telegram bot token, the mail password and the
  ipinfo.io token are encrypted in `config.yaml`.

Records of failed logons are removed after 30 days.

**LockWall does not store the passwords people type at a logon.** The Windows Event Log does not
expose attempted passwords, and LockWall does not record them.

**External communication happens only when you enable a feature that needs it:**

- an **online GeoIP provider** (ip-api.com over HTTP or ipinfo.io over HTTPS) — the attacker IP is
  sent to that provider;
- **Telegram** or **Email** notifications. A message names the attacker's address, the account that
  was tried and this server. While either is on, LockWall also asks `api.ipify.org`
  over HTTPS (fallback `checkip.amazonaws.com`) once an hour for the server's own public address,
  to name the server in notifications. The request carries no data; the service sees the server's
  address and LockWall's user agent. `off` in **Settings → General → Public IP** stops it. Version
  2.8.4 made this request even with notifications off; 2.8.5 fixed that;
- **update checks** — the signed release manifest from GitHub, nothing about your server;
- any future webhooks / integrations.

**The web interface is the one exception.** Its pages load their styles, icons and chart library
(Bootstrap, Bootstrap Icons, Chart.js) from `cdn.jsdelivr.net`, so that service sees the address of the
computer on which you open them in a browser. The LockWall service itself does not contact it. Without
Internet access the pages open unstyled and without charts; the protection does not depend on them.

If attacker IPs must never leave the server, use GeoIP mode **`Off`** or **`Local` (MaxMind)**.
You are responsible for ensuring your use of LockWall complies with the privacy, data-protection,
employment and logging laws that apply to your organization and jurisdiction.

---

## FAQ

### Q: How much resources does LockWall use?
**A:** Average 30-50 MB RAM, <1% CPU. Up to 100 MB during active attacks.

### Q: Can I use it on Windows Home?
**A:** Yes, but Windows Home isn't recommended for server tasks. LockWall works on all editions of Windows 10/11/Server 2016+.

### Q: What happens if LockWall crashes?
**A:** Service auto-restarts (Recovery configured in SCM). Block rules are stored in Windows Firewall — even if LockWall is down, IPs remain blocked.

### Q: Can I block entire countries?
**A:** Not directly via UI. You can use external scripts with GeoIP database + netsh.

### Q: Are attacker passwords stored?
**A:** **No.** LockWall only saves username and IP. Passwords aren't recorded — neither Windows nor LockWall does this.

### Q: How many IPs can be blocked simultaneously? **A:** Windows Firewall limit ~10000 IPs per rule. With 6 rules →
theoretically 60000 IPs. That is far more than a server normally needs.

### Q: Can LockWall protect HTTP/FTP?
**A:** Not in this version. Only RDP, OWA, SQL Server, and SSH. Future versions may extend support.

### Q: What if an IP keeps attacking?
**A:** Use Progressive Blocking (4th block = permanent), or manually **Make Permanent**. Consider blocking the entire subnet via CIDR.

### Q: How do I verify LockWall is actually blocking?
**A:**
1. Open **Blocked IPs** — should have entries
2. `netsh advfirewall firewall show rule name=LOCKWALL_BLOCK_7D` — should have IPs
3. Try RDP from blocked IP — should fail
4. **Health page** — Firewall sync should be OK

### Q: Can I integrate with SIEM (Splunk, ELK)?
**A:** API tokens and the current JSON endpoints can be used for basic automation
(see the **API Status** section above). A fully documented, versioned public REST API
(`/api/v1/…`) is planned for a future release.

### Q: Where is the database stored?
**A:** `C:\LockWall\data\lockwall.db` — SQLite. Can be backed up.

### Q: How to test without real attacks?
**A:** `lockwall.exe run --dry-run --web` — simulation mode (logs what it *would* block, without touching the firewall).

---

## Additional Resources

- **Website**: https://lockwall.app/
- **GitHub**: https://github.com/SMSerg2000/LockWall
- **Issues / feature requests**: https://github.com/SMSerg2000/LockWall/issues
- **Why LockWall is free**: [PHILOSOPHY.md](PHILOSOPHY.md)

---

**LockWall** — Protect your Windows Server like a real fortress! 🛡️
