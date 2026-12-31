# Changelog

All notable changes to **LockWall** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [3.4.3] — 2027-01-01

Full notes: [release v3.4.3](https://github.com/SMSerg2000/LockWall/releases/tag/v3.4.3). How LockWall detects and blocks attacks
has not changed.

### Added
- **An all-clear for the protection engine.** After the alert that the engine is not starting, LockWall now says when it is
  running again and how long the server had been without protection.

### Fixed
- **The message about an update is not lost when Telegram is busy.** Telegram accepts about twenty messages a minute in one
  group and tells the rest to wait. The updater keeps its message on disk, waits as long as it was told and tries again for up
  to 15 minutes; the service sends what is left. This starts to work with the release after 3.4.3, because 3.4.3 itself is
  installed by the updater you already have.
- **The alert that the protection engine is not starting** is sent again after every failed start until it gets through.
- **One update signature that does not verify is not an alert yet.** The description of an update and its signature are two
  files, and while a release is being published a server can get them from two different versions. LockWall checks again ten
  minutes later and sends the alert only if the signature fails again. Nothing is installed without a valid signature, now as
  before.

### Documentation
- *Privacy and Data Processing* in the user guide lists everything LockWall stores and everything it contacts.

---

## [3.4.2] — 2026-12-28

Full notes: [release v3.4.2](https://github.com/SMSerg2000/LockWall/releases/tag/v3.4.2). 3.4.0 and 3.4.1 were pre-releases for the
beta channel; everything in them is here.

### Added
- **An unfamiliar address gets five tries a day.** An outside address nobody has logged on from in 30 days is blocked for
  good after five failed logons within 24 hours, whatever the account (`detection.unfamiliar_addresses`, on by default,
  with a card in Settings). LockWall learns the known addresses from the Security log when it starts and then from every
  logon. RDP, other network logons and SSH count; the rule is off on a server with Exchange.
- **A reminder to exclude LockWall's folder in Microsoft Defender**, once a day until the folder is on the list. Defender
  can take a new version for malware and delete `lockwall.exe`. `defender.exclusion_reminder: false` turns it off.
- **An alert about an update that is not installing**: when a new version has been available for three hours and the server
  could not install it, once a day, with the reason.
- **The whitelist sorts by address** with a click on *IP / CIDR* in Settings, and Save keeps the order.
- `lockwall.exe` has the LockWall icon.
- Wording corrections in alerts and in the web interface.

### Fixed
- The settings of accounts that do not exist (since 3.3.0) and the limits of AD FS were used only after Save and forgotten
  when the service restarted, so a rule turned off came back with its defaults.
- A Security log that already has the largest size LockWall suggests no longer shows a banner telling to raise it.
- Adding LockWall's own folder to the exclusions is no longer reported as weakened settings of Microsoft Defender.

## [3.3.4] — 2026-12-24

Full notes: [release v3.3.4](https://github.com/SMSerg2000/LockWall/releases/tag/v3.3.4).

### Added
- **Five failures under accounts that do not exist are enough.** An address outside your network that gets *no such
  account* five times within 24 hours is blocked for good, whatever the names and however slowly it tries
  (`detection.unknown_accounts.max_attempts`). Slow bots that stayed below the other limits were blocked only on the
  20th attempt, hours after they started. A wrong password for an account that exists does not count here; addresses of
  your own network and every address on a server with Exchange are judged by different names only, as before.
- **A card in Settings, *Accounts That Do Not Exist*,** with a switch, the number of failed logons, the window and the
  block time. The switch also covers the rule of five different names from 3.3.0.

### Changed
- After an address is unblocked, its failures under accounts that do not exist are counted anew, so one more mistake of
  your own employee does not bring the block back at once.

## [3.3.3] — 2026-12-20

Full notes: [release v3.3.3](https://github.com/SMSerg2000/LockWall/releases/tag/v3.3.3).

### Changed
- **A subnet is blocked for good from its first block.** The ladder of a day, a week and then for good worked for a
  subnet only with progressive blocking on, which is off by default, so a subnet was blocked for a day at a time and
  let go once the temporary blocks of its addresses ended. `detection.subnet_blocking.permanent` is on by default, and
  configuration files saved by earlier versions get it on without any change. A subnet blocked for a day by 3.3.1 or
  3.3.2 is blocked again for good when its day ends.

### Added
- **A switch in Settings, *Block such a subnet for good*.** Turned off, a subnet is blocked for the minutes set next to
  it, and with progressive blocking on, longer each time it comes back.

## [3.3.2] — 2026-12-19

Full notes: [release v3.3.2](https://github.com/SMSerg2000/LockWall/releases/tag/v3.3.2). 3.2.3, 3.2.4, 3.3.0 and
3.3.1 were beta-only builds; everything in them is here.

### Added
- **A permanent block for an address that tries accounts that do not exist.** Five different accounts that do not exist
  (Windows answers *no such user*) from one address within 24 hours block it for good, like a password spray; a wrong
  password for an account that exists does not count. A bot that tries names slowly enough stays below the spray rule;
  until now it was blocked only on its 20th attempt of the day, and for a limited time. The setting is
  `detection.unknown_accounts`; the alert says *ACCOUNTS THAT DO NOT EXIST*.
- **A reminder every hour while Microsoft Defender detections keep coming.** While Defender keeps finding threats,
  once an hour comes the critical alert *Microsoft Defender keeps finding threats*: how many detections since the first
  one, how many since the last message, how many were not sent one by one because of the limit of ten alerts an hour,
  and which was the latest. The reminder itself is not held back by that limit. An hour without new detections ends
  the series.
- **A red banner for high and severe Defender detections.** High and severe detections of the last 24 hours show a red
  banner on every page of the web interface until a day has passed since the last of them. The banner survives a restart
  of the service: LockWall reads the last day of the Defender log when it starts, without sending those alerts again.

### Changed
- **A /24 is blocked by all of its addresses that are blocked now.** 3 addresses of a /24 that are blocked, however
  long ago, block the whole /24; `detection.subnet_blocking.window_minutes` (60 by default) adds the addresses unblocked
  within that many minutes, and 0 counts only the blocks in force. At the first start LockWall blocks every such /24
  at once and sends one summary instead of an alert per subnet, and a subnet whose block ends while its addresses are
  still blocked goes at once to the next step of the ladder; the subnets of one minute come as one summary too,
  *N subnets blocked again*, with the new term of each.
- **A detection from the web server process is called a likely break-in through a website.** When the process is
  `w3wp.exe` of IIS, or `php-cgi.exe` under it, the alert, the digest, the reminder, the banner and the log say that it
  looks like a break-in through a website on the server, and that the IIS logs and the site folders are the place to
  look. The log line is then an error even when Defender removed the threat.
- **A detection of LockWall's own program is an ordinary alert.** Until LockWall is code-signed, Defender sometimes
  takes the temporary copy that installs an update, or `lockwall.exe` of the service, for a threat of severe level.
  Such a detection comes as an ordinary alert, without the red banner and without the hourly reminder: a false alarm
  of a break-in would teach you to ignore the banner. Any other file in the same folders is treated like any
  detection.

### Fixed
- The log line saying that the limit of ten alerts an hour holds Defender alerts back now comes with every new wave,
  not once while the service runs.

## [3.2.2] — 2026-12-12

Full notes: [release v3.2.2](https://github.com/SMSerg2000/LockWall/releases/tag/v3.2.2). 3.2.1 was a beta-only build;
everything in it is here.

### Added
- **A button for a Security log that keeps less than a day.** The *Windows Security log* section of the Health page
  has a **Raise the log to ...** button next to the advice, and `lockwall.exe raise-security-log` does the same from a
  console. It sets the maximum size to the size the advice names, up to 1 GB, and removes no events. It changes
  nothing, and says why, when Group Policy sets the size, when the log is set to "Do not overwrite events" or when
  less than 2 GB of the disk would stay free. Only an administrator can press it, and the action is recorded in the
  Audit Log. The default 20 MB can keep only a few hours of events.

### Fixed
- **Setup no longer hangs after a click on a console window.** Setup ran LockWall's service steps as console
  programs, and a click on their window in the first seconds held all output, so Setup waited forever with an empty
  log. The steps now run without a console window, and their output goes to the Setup log. When 3.2.2 replaces
  3.2.0 or an older version, the older version is still removed by its own Setup, so its windows can flash once
  more: do not click them.
- **Banners change as soon as a button has done its work.** The banners at the top of every page were drawn only
  when a page was loaded, so after **Enable**, **Fix**, **Raise the log** or any other button a solved problem stayed
  on the page until it was reloaded. Now the page reads the banners again after every action.

## [3.2.0] — 2026-12-10

Full notes: [release v3.2.0](https://github.com/SMSerg2000/LockWall/releases/tag/v3.2.0).

### Added
- **LockWall says which failed logons it does not see.** When a protection that is on does not listen to the logon
  type its failures arrive with, such as OWA protection without logon type 8, or RDP with Network Level
  Authentication without type 3, a banner, the Health page, the log and `lockwall.exe security-log-status` say so.
  The Health page counts the failed logons that never reached the count, with the reason and the number of addresses;
  until the service has run for a day, it says since when it counts.
- **Microsoft 365 is never blocked on an Exchange server.** In a hybrid setup Exchange Online connects to the
  server itself. When Exchange Server is installed, the addresses of Exchange Online (Microsoft's published
  list of 30 November 2026) and any /24 that touches them are never blocked; their failures are still
  counted, and a burst sends a warning.
- **A device stuck with an old account, on Exchange servers.** When every failure from an address is under
  one account that does not exist or is disabled, LockWall does not block the address, since nothing can be
  guessed that way, and after an hour a 💻 warning names the address, the computer and the account. This
  applies only on Exchange servers: elsewhere bots that try one name over RDP look the same, and they are
  blocked as before.
- **The sa bait for SQL Server.** A failed login as `sa` from an external address is blocked at the first attempt;
  the list of bait names is the setting `detection.sql_bait_accounts`. Bots try `sa` from many addresses, each too
  rarely to be blocked by the regular limits.
- **A warning when the Security log keeps less than a day**, with the size that would keep a day and the
  command that sets it, and the command that turns off the Windows Filtering Platform audit when its noise
  fills the log.
- **Whitelist rows are checked.** An address with a port, an address with a number missing and a mask that
  most likely means another network are refused in Settings, and rows already in `config.yaml` are named in
  a banner and in the log at start, with how to write them.

### Changed
- **Failed logons that are not a password attack no longer count:** the password was right but a rule
  refused the logon (an expired password or account, the logon hours, a computer or a logon type the account
  may not use, the authentication firewall), or the domain failed. A user whose password has just expired is
  no longer blocked.
- **When Windows itself fails, the alert says so** and advises restarting Windows rather than the service; an
  open alert survives a restart so that the all-clear comes, and Win32k event 243, the desktop heap running
  out, can bring a warning well before blocks fail.
- **A firewall profile switched off by Group Policy is named as such.** The Enable button leaves it alone and
  says which Group Policy setting to change, and after Enable LockWall checks that the profiles went on. An
  unused profile that is off sends one warning.
- **A Defender setting weakened in the first ten minutes after boot** is checked again five minutes later
  before LockWall alerts.

### Fixed
- **A firewall profile turned off by Group Policy was reported as on:** LockWall looked for the policy under
  a wrong name.
- **The auditpol commands in LockWall's advice work in PowerShell and on Windows in any language:** the
  subcategory is given by its GUID, in quotes.
- **A queue of alerts that cannot be read is set aside** with one line in the log, instead of a warning
  every minute, and the queue is written to disk before it replaces the old file, so a power cut no longer
  leaves zeros.

---

## [3.1.0] — 2026-12-01

Full notes: [release v3.1.0](https://github.com/SMSerg2000/LockWall/releases/tag/v3.1.0).

### Fixed
- **A firewall rule no longer stops at about 576 addresses.** LockWall keeps the blocked addresses of each
  duration in one Windows Firewall rule and rewrites the rule when an address is added. On Windows Server
  2025 a command longer than about 8,191 characters was accepted without an error and without any effect:
  new attackers were detected and reported as blocked, but stayed unblocked, and five minutes later the
  regular check against the firewall removed them from the list. On Windows 11 a slightly longer command
  was refused with an error instead. A long list is now written through the Windows Firewall COM interface,
  and every write is checked: the addresses have to be in the rule afterwards.
- **A firewall that does not answer is no longer taken for an empty one.** When Windows does not answer a
  question about the firewall rules in time, LockWall keeps the last list it read and waits. It used to
  take the silence for an empty rule: every block was removed from LockWall's records and written back five
  minutes later as *Synced from firewall*, without its reason, and a new block in those minutes would have
  left a single address in the rule. Found in a user's log.
- **The update notice goes away after the update.** *LockWall X is available* stayed after that version was
  installed with the Update button, when the check had been started from the About page while automatic
  checking was off, which is the default.

### Added
- **A critical alert, Blocks are NOT being applied.** An address had to be blocked but could not be written
  to the firewall rule. The alert names the rule and the reason and comes again once an hour while this
  lasts; *Blocks are applied again* follows when a block goes through.
- **The installer names its version.** The first and the last screen of the Setup Wizard show it, *Welcome
  to the LockWall 3.1.0 Setup Wizard*, the error screen does too, and the file properties show it before
  the installer is run: Properties, Details, Subject. The file name `LockWall-Setup-x64.msi` stays the same
  for every release.

---

## [3.0.2] — 2026-11-30

Full notes: [release v3.0.2](https://github.com/SMSerg2000/LockWall/releases/tag/v3.0.2).

### Fixed
- **The list of blocked addresses stays readable after LockWall adds an address found in a firewall rule.**
  Every five minutes LockWall compares its database with the Windows Firewall rules and adds an address that
  is in a LockWall rule but missing from the database. It wrote the date of such an entry in a form it could
  not read back, and from then on every read of the list failed: the log showed `Failed to get blocked IPs:
  not enough values to unpack (expected 2, got 1)` every five minutes, the Blocked IPs page showed every
  address as *Synced from firewall*, the Health page showed a drift between the firewall and the database,
  and the CSV export of blocked addresses was empty. Blocking and unblocking were not affected. LockWall now
  writes the date in its usual form and repairs the dates already written on its first start, and one date
  it cannot read no longer hides the other blocks. Reported by a user.

---

## [3.0.1] — 2026-11-15

Full notes: [release v3.0.1](https://github.com/SMSerg2000/LockWall/releases/tag/v3.0.1).

### Fixed
- **Installing no longer changes permissions outside LockWall's own folder.** LockWall looked for its
  `config` folder next to `lockwall.exe` and, when there was none, one level up. A fresh install has no
  `config` folder yet, so on a computer with a folder named `config` in the root of drive C: LockWall took
  the whole drive for its own folder. The installer then did to the drive what it does to `C:\LockWall`: it
  closed the drive root to ordinary users, reset the permissions of the system folders and user profiles
  under it, and closed that `config` folder to everyone but administrators; programs then failed with
  *Access denied* in the user's own profile. The same code was in every version up to 3.0.0. LockWall now
  keeps its config, data and logs next to `lockwall.exe`; it looks one level up only from a `dist` folder
  that is not a drive root, or when its own database is already there. It never changes the permissions of a
  drive root, the Windows folder, Program Files, ProgramData, the Users folder or a user profile. Servers
  with LockWall in `C:\LockWall` were not affected. An affected computer has its LockWall log in
  `C:\logs\lockwall.log`, with `[FAIL] could not deny write access to C:\` in it; its folder permissions
  have to be restored by hand.

### Changed
- **AD FS: the alert that AD FS reaches the domain again says when the outage ended and how long it
  lasted**, for example *from 10:00:00 to 10:10:00, about 10 minutes*, and why it comes later: LockWall
  calls an outage over after 10 minutes without such failures. It named only the start, so a ten-minute
  outage looked twice as long.

---

## [3.0.0] — 2026-11-03

Full notes: [release v3.0.0](https://github.com/SMSerg2000/LockWall/releases/tag/v3.0.0). Versions
2.9.91 to 2.12.2 were never published; their changes are listed here. Nothing has to be redone after
the update: the first digit marks a new stage of LockWall, not a breaking change.

### Added
- **AD FS protection.** On a server with Active Directory Federation Services, LockWall reads the AD FS
  audit events in the Security log: 411, a failed user name and password check with the client address,
  and 1202, a successful one. A failure counts as an attack only when it comes from a password: a wrong
  password, a locked or a disabled account. Five of them from one address within 10 minutes block the
  address, as for RDP. The other failures come from your own people, so LockWall tells you about them
  instead of blocking: an expired password (the right password was typed) raises one alert, and AD FS
  losing its domain raises one alert per outage. A correct sign-in after failures from the same address
  raises the 🔓 alert, as for RDP. AD FS writes these events only when Windows audits **Application
  Generated**: the Health page shows whether it does and turns it on with a button, or run
  `lockwall.exe enable-adfs-audit`; `lockwall.exe adfs-status` shows everything on the server. The
  protection turns itself on where AD FS is installed; Settings has its switch and its own thresholds.
  The user guide explains how to set the domain account lockout threshold so that LockWall blocks a
  single attacker before the account locks.
- **A summary on your schedule.** **Settings → General → Summary**: every week or every day, the day of
  the week and the time, in server time. A daily summary counts the last 24 hours, and on a quiet server
  it shows every day that the service and the channel are alive.
- **Critical alerts stand out.** They start with a red stripe 🟥🟥🟥🟥🟥 as their first line: LockWall is
  down or its engine does not start, Windows Firewall is off or lets inbound connections in on the profile
  in use, LockWall cannot see attacks, a successful logon after failed attempts, a threat found by
  Microsoft Defender, Defender switched off or its log cleared, AD FS that cannot reach the domain. No
  other message uses 🟥, so searching the chat for it lists every critical alert. In email the subject
  starts with the stripe and the message with a red CRITICAL bar.
- **Alerts that the network kept back are no longer lost.** They wait up to a day and go out, oldest
  first, marked with the time they could not be sent.
- **A whitelisted address that keeps failing** is still never blocked, but 50 failed logons from it within
  10 minutes raise an alert, once an hour, with the user names it tried: usually a program with an old
  password that keeps locking the account.
- **Open connections are cut on a block.** A firewall rule leaves established connections open, and over
  a kept-alive HTTPS connection an attacker could try a few more passwords. LockWall now cuts the open TCP
  connections of a blocked address (IPv4).
- **A red banner when alerts cannot go out**, on every page: Telegram is on but its bot token cannot be
  read on this computer or is empty, or its chat ID is empty, or email is on but its SMTP password cannot
  be read. A config copied from a running server carries its secrets encrypted with that server's key,
  which another computer cannot read, and such a server silently stopped sending alerts.
- **A complete sample configuration**, `C:\LockWall\config.example.yaml`: every setting with its default
  and what it does. Copy what you need into `config.yaml`; a setting you leave out keeps its default and
  gets the new one when an update improves it.
- **Dashboard:** the Top Attackers table shows where each address is, as Blocked IPs does: the country
  with its flag and the city on a second line.

### Changed
- **Your own network is blocked for a day at most.** An address of your own network (10.x, 172.16–31.x,
  192.168.x, link-local and loopback, IPv6 included) gets an automatic block of **24 hours at most**,
  however long the block for other addresses is, Progressive Blocking steps included. A computer of your
  own with an old saved password, behind a mapped drive or a printer, no longer stays blocked until
  somebody notices; if the password is still there after a day, it is blocked again with a new alert.
  Manual blocks and **Make Permanent** are not limited. **Settings → Detection Settings → Local
  Addresses: Block for at Most**: 24 hours by default, or *No limit*.
- **The summary comes on Monday at 11:00 by default**; before, it came every Monday at 09:00 with nothing
  to choose. A period already reported is not reported again: after the update, the summary your server
  sent at 09:00 is not followed by another one at 11:00, and moving the time on the day of the summary
  does not repeat it. A Monday the service missed is still caught up.
- **A version that Microsoft Defender removed is not tried again by itself** after a restart of Windows
  or a day: Defender would remove it every time. LockWall waits for the next version; **Install now** on
  the About page still tries it at once.

### Fixed
- **When Microsoft Defender stops an update** and deletes the LockWall service along with the fresh
  build, the rollback now registers the service again from the restored files and starts it, and the
  alert names the Defender verdict; the same when the installer fails after it has removed the service.
  The old files came back, but the service did not, and the server had no protection until LockWall was
  installed again. The rollback is done by the version being replaced, so this protects updates from
  3.0.0 on.
- **Settings Save no longer changes block durations on its own.** A block duration outside the list,
  written in `config.yaml`, became permanent with any Save; it is now shown as its own item and kept. A
  source override of 0, permanent, showed as an empty field and the next Save removed it; it now shows 0
  and stays. The RDP override fields were on the page twice, and an edit in the RDP Protection card was
  lost; they are now only in RDP Protection, like the other sources.
- **An empty source override in `config.yaml` means the global value.** An empty `max_attempts` stopped
  the source from blocking anything, and an empty `block_duration_minutes` blocked permanently.
- On a very busy server the record number of the Security log can pass 4,294,967,295, and Windows starts
  again from 0. LockWall took that for a cleared log and lost the events of that second; it now reads on.
- On a busy server the Security and Application logs sometimes hand LockWall an invalid handle. LockWall
  now opens the log again at once and writes one warning an hour instead of an ERROR with a traceback.
- When Windows shuts down, the Event Log service stops before LockWall. The log readers, SSH included,
  now write one warning instead of an ERROR every second.
- AD FS servers: Windows Internal Database, the database AD FS keeps for itself, was taken for a SQL
  Server without protection. It accepts no network connections, and LockWall now leaves it alone.
- A fresh install no longer writes ERROR lines while LockWall looks for its own firewall rules, which do
  not exist yet.

---

## [2.9.6] — 2026-10-24

Full notes: [release v2.9.6](https://github.com/SMSerg2000/LockWall/releases/tag/v2.9.6). Versions 2.9.4
and 2.9.5 went to the beta channel only and were never published as stable; their changes are listed here.

### Added
- **Firewall profiles the server is not using right now.** Windows applies one of three firewall profiles
  depending on the network: Domain only on a computer in a domain that sees a domain controller, Private or
  Public otherwise. A profile that was off but not in use, for example Domain on a server outside a domain,
  got only a line in the log; blocks work in that state, but stop if the network type changes. Now it gets
  an amber banner on every page and the **Enable Windows Firewall** button on the Health page; turning on a
  profile that is not in use changes nothing for current connections. The same for a profile not in use
  that lets inbound connections in by default: an amber banner and the **Block inbound by default** button.
- **A subnet that comes back is blocked longer each time**, the way single addresses are. With Progressive
  Blocking on, a returning subnet gets the next longer step of the ladder: with the default ladder, a day,
  then a week, then a permanent block. The alert shows the strike with 🔄.
- **Successful-logon auditing.** When the audit policy records only failed logons, a day without RDP
  attacks leaves the Security log empty. LockWall reported such a log as silent, and the alert about a
  successful logon after failed attempts could not work (it reads event 4624). LockWall now checks this
  too: when successful logons are not audited, a quiet log is not an alarm, and an amber banner with the
  **Audit successful logons** button on the Health page (or `lockwall.exe enable-success-audit`) turns it
  on. LockWall does not change this setting on its own.

### Fixed
- **Blocked IPs:** the buttons of a subnet block (Make permanent, Make temporary, Unblock) led to a
  *Not Found* page; the slash of `203.0.113.0/24` broke the page path. They now work for a subnet as for an
  address.
- The Health page no longer shows the firewall check in green when the firewall state cannot be read.
- When the profile in use lets inbound connections in by default and another profile is off, the Health
  check names the open profile first.

---

## [2.9.3] — 2026-10-19

Full notes: [release v2.9.3](https://github.com/SMSerg2000/LockWall/releases/tag/v2.9.3). Versions 2.8.5,
2.9.0, 2.9.1 and 2.9.2 went to the beta channel only and were never published as stable; their changes are
listed here.

### Added
- **Alert on a successful logon after failed attempts.** The worst outcome of brute force is a guessed
  password. LockWall now watches successful network logons as well (Security event 4624 for RDP and
  OWA, `Accepted` lines from OpenSSH). When an address logs on successfully after 3 or more failed
  logons within an hour, you get an alert 🔓 with the account, the address, the service and the user
  names that were tried. Nothing is blocked automatically. Threshold and window: **Settings → Detection**.
- **Subnet blocking.** When 3 different addresses of one /24 are blocked within an hour, the whole /24
  is blocked for a day; the alert says *DISTRIBUTED* with 🌐. Public IPv4 only; never a subnet that
  overlaps the whitelist or holds this server's own public address.
- **Weekly summary.** Every Monday at 09:00 server time: the week's blocks by service, failed logons,
  the busiest addresses, and the state of the firewall, the Security log and logon auditing 📊.
  **Settings → General → Weekly summary** turns it off.
- **Blocked IPs keeps your place.** After Make permanent, Make temporary or Unblock the page returns to
  where you were and keeps the sort order. The **Actions** header sorts by block type: temporary
  blocks first, click again for permanent first.

### Security
- **Secrets in config.yaml are encrypted.** The Telegram bot token, the SMTP password and the
  ipinfo.io token are stored encrypted with a key of the server (Windows DPAPI), so a copy of
  `config.yaml` is useless on any other computer. LockWall encrypts them itself once the service has
  been running for 10 minutes. Settings no longer shows them: leave a field empty to keep the saved
  value. An administrator of the server can still recover them; the protection is against copies of
  the file.

### Changed
- **The whitelist you see is the whitelist that works.** The protection checked a copy of the whitelist
  in its database that was only ever added to, so an address removed in Settings stayed unblockable.
  The database now follows `config.yaml`. On the first start, entries that only the database had are
  added to `config.yaml` and shown in Settings, so the upgrade never takes protection away.
- **Settings take effect on Save**: detection thresholds, subnet blocking, the server label and the
  whitelist no longer wait for a restart. `config.yaml` is written atomically.
- **The server's public address is looked up only while Telegram or Email is on.** 2.8.4 asked
  `api.ipify.org` on every server, including servers that send no notifications.
- **A failed update is not retried in a loop.** A version whose installation stopped the service and
  failed is retried automatically only after Windows restarts or after 24 hours; **Install now** still
  tries at once.

### Fixed
- Under a heavy attack the Security and Application log readers re-read their whole backlog every
  second; unprocessed events are now kept between cycles.
- IPv6: blocked IPv6 addresses no longer drift apart from the database, the web forms accept IPv6
  addresses and subnets, and local IPv6 addresses are never sent to an online GeoIP service.
- An address unblocked in the database but still in the firewall rule is taken back into the database
  by the next reconciliation. A block list longer than a netsh command line (about 1,900 addresses) is
  written through the Windows Firewall COM interface. The local MaxMind database is opened once.
- Cancelling the *Unblock?* confirmation no longer leaves the button disabled with a spinner.

## [2.8.4] — 2026-10-17

Full notes: [release v2.8.4](https://github.com/SMSerg2000/LockWall/releases/tag/v2.8.4). Versions 2.8.2
and 2.8.3 were internal builds and were never published; their changes are listed here.

### Added
- **A firewall that is on but lets everything in is reported, and can be fixed.** Every Windows Firewall
  profile has a default inbound action. When it is Allow, every inbound connection that no rule
  explicitly blocks gets in, with the firewall switched on. Windows Security shows such a profile in
  red; LockWall showed green, because it only checked whether the firewall was on. LockWall's own blocks
  keep working (block rules win), but everything else listening on the server is reachable. LockWall now
  reads the default inbound action of every profile. When the active profile allows inbound connections
  by default, it says so in the log, on every dashboard page, on the Health page and in `lockwall.exe
  firewall-status`, and sends one alert; a switch while it runs is noticed within ten seconds. **Block
  inbound by default** on the Health page, or `lockwall.exe block-inbound`, shows which listening ports
  have no allow rule and will close, creates an allow rule for the real RDP port first, arms the
  10-minute automatic revert, then switches inbound to Block and leaves outbound as it was. LockWall
  never does this on its own, and leaves a setting that comes from Group Policy to the GPO.
- **Alerts you can search by icon.** Every Telegram message starts with an icon for its type:
  ⛔ an attacker was blocked, 🧱 Windows Firewall, 🦠 Microsoft Defender, 📜 the Security log or logon
  auditing, 💾 SQL Server without SQL protection, 🔧 LockWall itself, 📦 automatic updates, 🧪 a test
  message. Each icon belongs to one type only. Service alerts keep a second icon for how serious they
  are: 🚨 needs action, ⚠️ a warning, ✅ back to normal.
- **The server's public address in every message.** `Server: SERVER01 (203.0.113.5)` instead of
  `Server: SERVER01`, in Telegram, in email and in the email subject. LockWall looks the address up at
  `api.ipify.org` over HTTPS once an hour, with `checkip.amazonaws.com` as a fallback. This is a new
  outbound request, made whether or not notifications are on; only the request itself leaves the
  server. **Settings → General → Public IP**: empty for automatic detection, an address to use as
  typed, `off` to leave it out and stop the lookup. A message never waits for the lookup.

### Changed
- A password spray inside a block message is marked 🎯 instead of ⚠️, so searching for warnings no
  longer finds blocks.
- The User Guide says that a Telegram group works as well as a private chat (use the group's Chat ID
  with its minus sign), and its privacy section lists the public address lookup.

## [2.8.1] — 2026-10-12

Full notes: [release v2.8.1](https://github.com/SMSerg2000/LockWall/releases/tag/v2.8.1).

### Added
- **Slow brute force is blocked.** The regular rule blocks an address after 5 failed logons within
  10 minutes, so an attacker who keeps a slower pace, one attempt every half an hour for example,
  never reached it. LockWall now also blocks an address after 20 failed logons within 24 hours,
  counting RDP, OWA, SQL and SSH together. The block lasts as long as a regular brute-force block,
  the reason reads *Slow brute force*, the Blocked IPs page marks it **SLOW** and the alert says
  *SLOW BRUTE FORCE*. On by default; tune it in Settings or in `detection.slow_bruteforce` in
  `config.yaml`.

## [2.8.0] — 2026-10-12

A serious fix, released straight to all servers. Full notes:
[release v2.8.0](https://github.com/SMSerg2000/LockWall/releases/tag/v2.8.0).

### Fixed
- **SQL protection now works with SQL Server in any language.** SQL Server writes the address of a
  failed logon (event 18456) as `[CLIENT: address]`, but translates the word *CLIENT* into the
  language of the instance. LockWall looked for the English word only, so on a SQL Server
  installed in another language SQL protection read every failed logon and counted none of them.
  LockWall now reads the address whatever the word in front of it is, checks that it is a real
  IPv4 or IPv6 address, and still leaves local connections alone.

### Added
- **A failed SQL logon without an address LockWall can read is reported** as a warning in the
  log, at most once an hour, instead of being skipped silently.

## [2.7.4] — 2026-10-11

Contains 2.7.3, which was never published, plus two fixes. Full notes: [release
v2.7.4](https://github.com/SMSerg2000/LockWall/releases/tag/v2.7.4).

### Added
- **Microsoft Defender detections and protection switches go to Telegram and Email.** LockWall
  reads the Defender event log once a minute and reports what Defender finds (the threat and its
  severity, where it was found, the process and user it ran under, what Defender did about it, and
  whether it ran inside SQL Server), real-time protection switched off (a red banner on every page,
  an hourly reminder and a message when it is back), a setting that weakens Defender, a change
  reverted by Tamper Protection, an emptied Defender log and the Defender service not running.
  Four or more detections within a minute come as one digest; after ten alerts in an hour the rest
  go to the log only. The new `defender` section in `config.yaml` is on by default and harmless
  next to another antivirus; there is a switch in Settings and `lockwall.exe defender-status`.
- **A firewall switched off is noticed within ten seconds** instead of on the next five-minute
  check — the same alarm as before, just in time.
- **The updater waits two minutes before declaring success** and requires the protection engine
  to report that it is active. If the service dies or the engine does not come up, the previous
  version is restored and the alert says what happened.
- **An unreadable database no longer leaves the service running with nothing inside.** The file
  is set aside as `data\lockwall.db.unreadable-<date>`, LockWall starts with an empty database,
  reads the active blocks back from the Windows Firewall rules and sends an alert that says what
  was lost (history, web users and API tokens; the admin password is back to the default). If the
  engine still cannot start, an alert goes out on the third failed attempt and when LockWall gives
  up, at most once an hour.
- **SQL Server without SQL protection is pointed out** — a line in the log, a banner on every page
  and one alert when a running SQL Server service is found while SQL protection is off.

### Changed
- A Defender setting that keeps flipping by itself no longer floods the chat: it is reported twice
  within two hours, then muted (one message says so) until it has stayed unchanged for a day.
- A Tamper Protection event that reverted a change which changed nothing (`0 -> 0`) goes to the
  log instead of Telegram.

## [2.7.2] — 2026-10-09

The first stable release since 2.6.8. It includes 2.6.9, 2.6.10, 2.7.0 and 2.7.1, which were
tested on the beta channel. Full notes: [release v2.7.2](https://github.com/SMSerg2000/LockWall/releases/tag/v2.7.2).

### Added
- **LockWall warns when Windows stops writing the Security log.** If the log is full and set to
  *Do not overwrite events*, Windows silently stops recording failed logons, and LockWall went
  blind while still showing *Running*. It now checks the log at start and every five minutes:
  a red banner, a Telegram or email alert, hourly reminders and a message when the log recovers.
  *Fix the Security log* on the Health page (or `lockwall.exe fix-security-log`) saves a copy and
  switches the log to *Overwrite events as needed*; `lockwall.exe security-log-status` checks it
  from the console.
- **The audit policy is watched while the service runs**, not only at start. If failed-logon
  auditing is switched off, LockWall turns it back on (`audit.auto_enable`, on by default) and
  tells you, or raises an alert.

### Fixed
- **Failed logons in the first minutes after a Windows boot are counted.** The service starts two
  to three minutes after Windows. On the first start after a boot LockWall now reads the event
  logs back to the boot, but no further than `time_window_minutes`; a restart within the same
  boot reads nothing twice.
- **Health page cards** *Audit Policy*, *Security Log* and *System* show real checks. Since 1.6.0
  they said *Checking...* forever.

### Security
- **Email checks the SMTP server certificate.** STARTTLS accepted any certificate; port 465 now
  uses SMTP over SSL. `notifications.email.insecure_ssl: true` is the explicit opt-out.
- **A tighter update path.** The updater's working folder is limited to SYSTEM and
  Administrators; the installer is checked against the signed manifest once more right before it
  runs; a bad signature or a mismatching installer raises an alert instead of a log line.
- **OpenSSL 3.5.7** (Python 3.14.7) instead of OpenSSL 3.0, whose support ended on
  7 September 2026.

### Changed
- **The log is in English.** All 165 messages that were not in English yet are translated, and the
  `config.yaml` created at install is in English too, with an `update` section (off).
- **The installer's error screen says what to do:** restart Windows, run setup again, and check
  that the LockWall service is running.

## [2.6.8] — 2026-09-21

### Added
- **`lockwall.exe` carries publisher, product, description and version in its
  file properties.** Those fields were empty before: Windows showed an unnamed
  executable. *Properties → Details* now shows `Serhii Smoktii` and `LockWall`,
  the same publisher the installer carries. An executable with no identity is one
  of the things antivirus machine-learning models hold against a file, and the
  effect is measurable: 2.6.7 was flagged by seven engines on VirusTotal
  including Microsoft Defender, this build by four — Defender, Elastic and
  Skyhigh are gone. Not a substitute for a code-signing certificate, but if you were holding
  off because Defender complained, this is the build to take.

## [2.6.7] — 2026-09-21

### Added
- **The About page says whether the installed version is a pre-release or the
  stable one**, next to the version number. This is about the file on disk, not
  about the update channel in Settings: a pre-release is simply a version newer
  than the one currently in the stable channel. Once it is released to everybody
  the label becomes *stable* by itself — nothing to reinstall, it is the same
  file. If LockWall cannot tell what is in the stable channel (checks off, no
  network, own mirror), no label is shown: saying "stable" when it might not be
  true would be worse than saying nothing.

## [2.6.6] — 2026-09-21

### Fixed
- **Commands other than the service itself now write to the log.** Only the service and
  three commands did; everything else wrote to a logger with nowhere to write. The most
  important one was the firewall safety net: when you enable Windows Firewall from
  LockWall, a scheduled task turns it back off unless you confirm your access still
  works — and that revert, running with nobody at the console, left no trace at all. The
  same applied to `enable-firewall`, `confirm-firewall`, `install`, `uninstall`, and to
  the startup message about certificate verification, whose failure quietly explains why
  notifications later stop arriving. If LockWall cannot write its log, it keeps running
  anyway.

## [2.6.5] — 2026-09-21

### Added
- **The About page marks a server that is on the beta channel**, next to the
  version. Beta servers receive releases before everyone else; until now that was
  visible only in *Settings*. Releases keep one version number across channels:
  what reaches stable is the same file, byte for byte, that was tried on beta.

## [2.6.4] — 2026-09-21

### Fixed
- **SSH scanners that present a username and drop the connection before sending
  any password were invisible.** sshd records such a probe as `Invalid user X from
  IP port N` followed by `Connection reset by invalid user … [preauth]` — and never
  writes the *Failed password* line, the only line LockWall had counted since SSH
  protection appeared in 2.1.0. A bot cycling through `root`, `admin` and `user1`
  could knock all day without a single block. Unknown usernames now count as
  attempts, as fail2ban treats them by default; wrong passwords sent for an unknown
  user count as well. Connection close/reset lines are still ignored — they belong
  to a probe that has already been counted. Reported by a LockWall user; thank you.

## [2.6.3] — 2026-09-21

### Fixed
- **The *Updates* switches in Settings now take effect immediately**, as the page
  says. In 2.6.2 the running service kept its previous settings until it was
  restarted: you could enable update checking, press *Save*, see the confirmation
  — and the service still would not be checking. *Check now* on the About page
  worked, which made it easy to miss. Coming from 2.6.2 with updates that never
  seemed to start: restart the service once, or install this release by hand.
- **No warning in `logs\update.log` when an update succeeds.** The installer
  starts the service itself; LockWall then tried to start it again and logged the
  resulting "already running" as a warning. The outcome was always correct.

### Added
- The service log states the update settings at startup — channel, how often it
  checks, and whether installing is automatic. Handy for reading the state of many
  servers from their logs instead of opening each web interface.

## [2.6.2] — 2026-09-20

🔄 **Automatic updates — signed, verified, rolled back if needed.**

### Added
- **Automatic updates, off by default.** LockWall makes no outbound requests
  unless you enable checking in *Settings → Updates*. When enabled, the service
  fetches two small files from the release page every 10 minutes — the manifest
  and its signature — and sends nothing about your server. With *Install updates
  automatically* it installs new releases on its own; otherwise you get a banner,
  an *Install now* button on the About page and `lockwall.exe update`.
- **Every update is signed.** The manifest is verified with a key built into
  LockWall *before* it is parsed; the installer must match the size and SHA-256
  from the signed manifest; HTTPS is enforced through redirects; an older version
  is never installed. A backup key is built in for rotation.
- **Installs when quiet, verifies, rolls back.** Waits for two minutes without new
  blocks (at most half an hour), copies the program aside, installs silently from a
  one-off scheduled task, restarts the service and checks that the new version is
  actually running — otherwise the previous files are put back. Outcome to the
  log, the About page and Telegram/Email. Blocked IPs stay blocked throughout.
- **Waves:** a `beta` channel gets releases first, then a growing share of `stable`
  servers; membership is computed locally, no server names travel anywhere.
- New commands `check-update` and `update`; Updates card in Settings; update panel
  on the About page.
- **Windows Firewall is watched while LockWall runs.** Switched off → ERROR in the
  log and an alert to Telegram/Email within five minutes, hourly reminders, and a
  message when it is back on. The startup warning reaches Telegram/Email too.

### Changed
- Blocked IPs are reconciled with Windows Firewall every few minutes, not only
  when someone opens the Blocked IPs page.
- Faster handling of large attacks: in-memory whitelist, per-address firewall
  updates no longer hold up other addresses, dashboard statistics no longer pause
  detection.
- Python runtime updated to 3.14.

### Upgrading
Install the MSI over any 2.x version; settings, database and blocked IPs are
kept. This is the last manual update if you enable automatic ones afterwards.

## [2.4.5] — 2026-08-22

🔥 **Windows Firewall awareness, hardened permissions, and a faster service.**

### Added
- **LockWall now tells you when Windows Firewall is switched off.** Until now it
  would detect attacks and create blocking rules that Windows silently never
  enforced — the dashboard filled up, notifications arrived, and the traffic kept
  flowing. The worst kind of broken protection is the kind that looks like it is
  working. The warning appears at service start (log), in a banner on **every**
  page of the web interface, on the new **Health** page, and on the installer's
  final screen — many people install through the MSI and never see a console.
- **One-click "Enable Windows Firewall"** on the Health page, or
  `lockwall.exe enable-firewall` on a server without a browser. Your RDP is
  protected first: LockWall reads the **real** RDP port from the registry (not
  just 3389) and creates an allow rule for TCP **and** UDP, inbound **and**
  outbound, *before* switching the firewall on. You also get a pre-flight list of
  everything currently listening, so you can see what would become unreachable.
- **Safety net against locking yourself out** — unless you confirm that access
  still works, the firewall switches back off within 10 minutes. Lost your
  session? Do nothing: the server reverts on its own. Configurable via
  `firewall.revert_timeout_minutes`. LockWall never enables the firewall on its
  own — that changes what every service on the machine can reach, so it stays
  your decision. Blocked attackers stay blocked throughout: Windows evaluates
  block rules before allow rules.
- **New commands for headless servers:** `lockwall.exe firewall-status` /
  `enable-firewall` / `confirm-firewall`.
- **The service description now carries the running version**
  (`services.msc → LockWall → Properties`), so you can tell which build a server
  is on without opening the web interface. Refreshed at every start, even if you
  updated by replacing files by hand.

### Security
- **The configuration and data folders are now restricted to SYSTEM and
  administrators.** They used to inherit permissions from the drive root that let
  **any** local user read `config.yaml` — the Telegram bot token, the SMTP
  password, and the key used to sign web sessions, which is enough to forge a
  cookie and enter the web interface as an administrator without a password.
- **The installation folder is now protected against modification.** The root of
  the system drive grants every authenticated user Modify permissions on
  everything created inside it, so any user of the machine could replace
  `lockwall.exe` and have the LockWall service run their code as SYSTEM at the
  next start. Write access is now limited to SYSTEM and administrators; reading
  stays open so logs remain available for diagnostics without administrator
  rights.
- Permissions an administrator granted to **specific accounts** are left
  untouched — the lockdown removes access for broad groups, not for people you
  trusted on purpose. Existing installations are corrected automatically on
  update or service start.

### Changed
- **LockWall no longer unpacks itself on every start.** It used to be a single
  self-extracting executable writing ~17 MB to a temporary folder each time it
  ran; the program files now sit next to the executable and load directly. The
  service starts noticeably faster and the spurious *"did not respond in a timely
  fashion"* warning (Event 7039) is gone.
- **Updates run unattended and ask nothing.** Blocked IPs stay blocked
  throughout, because the rules live in Windows Firewall rather than inside
  LockWall.

### Fixed
- **The web interface could start returning "Internal Server Error"** after the
  service had been running for a while. Windows cleans up temporary folders
  periodically — even while a service is running — and took the web interface's
  files with it. Protection kept working throughout; only the web interface was
  affected. With the unpacking gone, so is the cause.
- **The Health page reported the firewall check as "ok" while the firewall was
  off** — it only compared rule counts, which exist regardless of whether Windows
  enforces them.
- **The installer could freeze indefinitely with the progress bar full.** Windows
  consoles pause any program writing to them while text is being selected, so a
  single stray mouse click was enough — trivially easy over RDP. This also
  protects console runs, where the same click would have frozen the protection
  engine.

### Documentation
- The **API section** now documents what to do with a token, not just how to
  create one: every endpoint with its required role, error codes, and PowerShell
  examples rather than curl only. Note that blocking and unblocking IPs is not
  yet available through the API — that arrives with the versioned `/api/v1`.

---

## [2.1.0] — 2026-07-12

🔑 **SSH protection & bulletproof startup.**

### Added
- **SSH brute-force protection** (Windows OpenSSH Server) — LockWall watches the
  **OpenSSH/Operational** event log and auto-blocks IPs with repeated failed
  `sshd` logins. Attempts share thresholds with RDP/OWA/SQL — one attacker, one
  block, whichever door they knock on; progressive blocking and password-spray
  detection apply too. Off by default: **Settings → SSH Protection** (requires
  OpenSSH Server; service restart to apply).
- **`lockwall.exe test-notify`** — send a test Telegram/Email notification from
  the console to verify delivery without waiting for a real attack.

### Reliability
- The service now **survives early system boot**: engine initialization retries
  with backoff while Windows Firewall (BFE) is still starting, the service
  registers dependencies on BFE/EventLog, and install configures an SCM
  auto-restart recovery policy. No more silent startup deaths (Event 7034).
- **Web UI is isolated from protection** — a busy dashboard port no longer
  takes the blocking engine down; the web retries in the background.

### Fixed
- Telegram/SMTP notifications sent by the service could fail certificate
  verification (`CERTIFICATE_VERIFY_FAILED`) despite a valid certificate.
  TLS trust now uses the **native Windows certificate store**, with
  verification kept ON.

---

## [2.0.0] — 2026-06-28

🎉 **First public release.**

LockWall is now available to everyone as free proprietary freeware —
all three protocols, every feature, no license key, no seat limits.

### Protection
- **RDP, OWA & SQL Server** brute-force monitoring in a single Windows service
- **Password spray detection** — blocks IPs probing multiple usernames
- **Progressive blocking** — escalating duration for repeat offenders (1h → 24h → 7d → permanent)
- **Whitelist** with CIDR support, so you never block trusted networks
- **GeoIP** enrichment — opt-in by design (**off by default**, safest start).
  Pick a provider in Settings: **ipinfo.io Lite** (token, commercial-OK with
  attribution that LockWall shows automatically), **Local MaxMind** (offline,
  bring-your-own .mmdb), or **ip-api.com Free** (personal / non-commercial only)

### Web interface
- Dashboard, Blocked IPs, Analytics, Logs viewer, Health, Audit Log
- Multi-admin **User Management** with RBAC (Admin / Viewer)
- **Settings** — full configuration from the UI, no YAML editing required

### Integration
- **Telegram + Email** notifications on every block
- **CSV export** and **API tokens** (Bearer / X-API-Key)

### Installation
- **MSI installer** (`LockWall-Setup-x64.msi`) — presents the license, installs to
  `C:\LockWall`, and registers + starts the Windows service automatically
- Each release ships a **SHA-256 checksum** and a **VirusTotal** scan for verification

---

[2.1.0]: https://github.com/SMSerg2000/LockWall/releases/tag/v2.1.0
[2.0.0]: https://github.com/SMSerg2000/LockWall/releases/tag/v2.0.0
