<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logotype-dark.svg">
    <img alt="Ulexite" src="docs/assets/logotype-light.svg" width="380">
  </picture>
</h1>

> Based on [ResmonX](https://github.com/Zierchz/ResmonX), created by **[Zierchz](https://github.com/Zierchz)**, its original author. Ulexite is an independent continuation maintained by [blacknoize404](https://github.com/blacknoize404); it is not affiliated with or endorsed by the original author.

A modern resource monitor for Windows — a lightweight alternative to Resource Monitor (`resmon`) and Task Manager, built with Tauri and Rust. It is named after ulexite, the "TV stone", a mineral whose fibers carry the image of what lies beneath to its surface.

Ulexite polls the system every 1.5 s (adjustable in Options) and renders live CPU, memory, disk, network, GPU and battery metrics with rolling-history sparklines, severity-colored readings, and sortable per-process and per-service tables.

**Download:** see the [releases](https://github.com/blacknoize404/Ulexite/releases) (Windows 10/11). The installer has no code-signing certificate yet, so Windows SmartScreen may ask first: **More info** → **Run anyway**. Coming from ResmonX, the first start copies its settings, history and statistics; ResmonX itself stays installed.

## Features

Fifteen sections plus Options, each backed by a single snapshot pulled from the Rust backend. Most sections use a two-column layout: sticky summary cards on the left, detailed tables and grids on the right.

- **Overview** — What is going on right now. One line of **notices** says what needs a look: programs that aren't responding, possible leaks, a drive running out of space, in bad health or with new errors, the antivirus, firewall or UAC off, and services, drivers or startup programs added or changed in the last 24 hours. Each notice opens the place to deal with it, and can be hidden until it changes. Below, a card per resource (CPU, RAM, disk, network, each GPU, battery) with its graph and the programs using it most, every program added up into one row. Click a card for its section, a program for its processes, or right-click it for the process menu.
- **CPU** — Global usage and *effective* frequency (measured via PDH, not just the base clock), the logical cores as load-colored bars or as mini history graphs, top processes by CPU, and the Windows service list with state badges.
- **Memory** — Physical composition bar (in use / modified / standby / free), committed charge vs. limit, cache, hard faults/sec, and processes by working set / virtual size, plus a **Kernel memory** card (non-paged pool with its graph — one that keeps growing points at a driver leak — paged pool and total handles).
- **Disk** — Aggregate read/write throughput and four subtabs:
  - **Storage** — one block per physical disk with its model, type (NVMe SSD / SSD / HDD), bus and size; its health (SMART): Windows' verdict, temperature, % of life used, data written, hours powered on and media errors, with spare, power cycles and unsafe shutdowns on hover (NVMe drives report it all without admin rights; SATA drives need admin mode for anything past the verdict); and its **trend**: Ulexite records each disk's health every day and charts new errors, temperature and data written, so an old error count can be told from one that keeps growing; activity and transfer graphs; and the partitions that belong to it (EFI, Microsoft reserved, recovery, data), drawn as a proportional strip and listed with drive letter, file system, size and free space. USB drives and SD cards get an **Eject** button (safe removal, like the Windows tray icon).
  - **In use** — every open file and the app holding it. **Release file** closes just that handle inside the app; **Close app** ends it. Use it when Windows refuses to delete or move a file.
  - **By file** — per-file read/write activity (ETW).
  - **Processes** — top processes by disk I/O. **Hide Microsoft** leaves out Windows' own processes and everything signed by Microsoft.
- **Network** — Summary throughput and connections, per-interface RX/TX, per-process network activity (ETW, listing every process so rows don't come and go between refreshes), active TCP connections (with latency and % of data resent per connection in admin mode, and a live **Ping** in the right-click menu), listening ports, and the active block rules. Process rows show the app's icon. Next to each connection, **Remote host** shows the name behind the address: in admin mode the one the program asked DNS for; otherwise, in gray, the one reverse DNS gives, which is often the hosting company's. Reverse lookups ask your DNS server about public addresses only, while the Connections tab is open; hide the column to stop them. **Data usage** adds up what each program downloaded and uploaded over the last 24 hours, 7 days or 30 days, for all networks or just one (a phone hotspot, say); it counts in admin mode while Ulexite runs, leaves out traffic inside the PC, and under a VPN counts each byte once, on the real network. Phone companies also count packet headers, so their figure runs a little higher. The **Adapters** subtab is `ipconfig /all` made readable: per adapter its IPv4 / IPv6 addresses, gateway, DNS servers, DHCP server and time left on the lease, MAC, MTU and link speed, and for Wi-Fi the network name, a live signal graph (% and dBm), band, channel, standard and link rate. **Copy** puts an adapter's settings on the clipboard, **Renew IP** asks the DHCP server for a new lease (admin mode), and **Flush DNS cache** empties the resolver cache. In Adapters, **Public IP** shows the address your connection has on the internet: it asks [ipify.org](https://www.ipify.org), only when you press it.
- **Processes** — Sortable, filterable table of every process: description, user, threads, CPU %, RAM, virtual size, disk read/write per second, plus company, start time, path, command line, hosted services and handles from the **Columns** picker (your choice is remembered). Advanced columns, also in the picker: session, integrity level, elevated, architecture, priority, GDI and USER objects (where GUI leaks show), page faults (total and per second), peak memory, paged and non-paged pool, CPU time and I/O operations per second. Without admin mode, other users’ and system processes leave the token-based ones (integrity, elevated, architecture) blank. A **Signature** column and an **Unsigned only** button check each executable’s Authenticode signature (embedded or through a system catalog), once per file and only while one of them is on. In the detail panel, **Modules** shows each DLL’s signature too, and clicking a module opens its file details, with a way back to the process. The filter also matches description and user. Right-click for actions (see below). See [Process list and tree](#process-list-and-tree).
- **Services** — Every Windows service with its state, start type and description. Start, stop and restart a service, or change its start type (automatic, delayed, manual, disabled).
- **Startup** — The programs that run at sign-in, from the registry Run keys, the Startup folders and scheduled tasks with a sign-in or boot trigger (Windows' own `\Microsoft\` tasks behind a **Windows tasks** switch). Enable or disable each one the way Task Manager does (`StartupApproved`; tasks are switched in Task Scheduler itself), open its location, or remove it (Startup folder shortcuts go to the Recycle Bin; a removed task is deleted). Entries whose program is gone are flagged; machine-wide entries need admin mode.
- **Programs** — The installed programs, from the Uninstall registry keys (all users, 32-bit and this user): publisher, version, install date, size, and leftovers whose uninstaller is gone. **Uninstall** runs the program's own uninstaller (Windows Installer products through `msiexec /x`), **Repair or change** its modify command; Windows components and updates sit behind a switch. **Open in Registry** — here and in the Services, Drivers and Startup menus — opens Regedit at the entry's key.
- **Drivers** — Every kernel driver with its state, start type, file, description and company, which ones are loaded in memory and which point to a missing file; start, stop or change the start type (drivers Windows needs to boot stay locked). A **Devices** view shows the hardware as a tree by class, like Device Manager, with problem devices marked.
- **History** — A log of processes started and ended (lifetime, exit code), TCP connections and listening ports opened and closed, sustained high CPU (over 30 % of the machine for 10 s), **changes to what runs** — services and drivers installed, removed or with a new start type or path, and startup entries added, removed, turned on or off or with a new command, checked every minute and against the last run, so what changed while Ulexite was closed shows up too — and Windows errors and warnings from the System and Application logs. With admin mode, ETW catches even processes that live a few milliseconds; without it, processes are found by comparing refreshes. Kept on disk (`%LOCALAPPDATA%\Ulexite\history.jsonl`, capped at 10 MB), filterable by category and text, and clearable.
- **Statistics** — Minimum, average and maximum of CPU, memory, GPU, disk read/write and network down/up over the last 10 minutes, hour, day or week, each drawn as a min–max band with the average on top; hover for any point's values. **Compare** any of them with the period before, yesterday or a week ago: its average is drawn as a dashed line, with how much each metric moved. **Export CSV** saves the series, comparison included. Data is kept for 15 days in `%LOCALAPPDATA%\Ulexite\stats.jsonl`; time Ulexite wasn't running stays blank. Under each graph, the programs (by exe name, all their processes together) that used the most in the period: average CPU and memory, bytes read, written, received and sent (network per program needs admin mode).
- **GPU** — Every adapter, integrated graphics included: usage by engine, dedicated and shared memory, and the processes using it, for any vendor. On NVIDIA cards it adds core/memory clocks, temperature, power draw and performance state (P-state).
- **Battery** — Charge level and state, power draw with a sparkline, estimated time remaining, health (full-charge vs. design capacity), capacity, voltage and Windows battery saver. The **power plan** and Windows' **power mode** (efficiency, balanced, performance) can be read and changed there. *(Desktops without a battery show a notice, and the power plan.)*
- **System** — A hardware spec sheet: computer and motherboard model, BIOS, Windows version and uptime; processor (socket, cores, base clock, caches); memory slots and every RAM module (size, type, speed, manufacturer, part number); graphics adapters with driver version; disks; and network adapters. **Copy specs** puts it all on the clipboard as plain text, and **Save PDF** / **Save image** export it as a branded spec sheet: white paper in the app's colors and type, the logotype in the header, the logo's ECG line as a watermark. The PDF is printed by WebView2 itself, so its text stays selectable. A **Security** card shows at a glance the antivirus (on, signatures up to date), the firewall per network profile, the UAC level, the last installed update and any pending restart, Secure Boot, memory integrity, Smart App Control and BitLocker per drive (admin mode); only what needs attention is colored, and a button opens Windows Security.

### Process list and tree

The process table in Processes switches between a flat **list** and a **tree** where each process hangs under the one that started it. In the tree, a parent row shows the **total of its branch** (RAM, CPU, disk, network, threads…), with a badge counting how many processes it adds up, so a browser's twenty helper processes read as one number.

Sorting by name splits the table into **Apps** and **Background processes**, as Task Manager does. A process counts as an app when it owns a visible window (the same rules as Alt+Tab), along with helper processes of the same executable below it; app rows carry a small window mark in every sort order. The split can be turned off in Options.

### Process details

**Details** in the right-click menu, or a double-click on any process row, opens a side panel for that process: live CPU, memory and disk graphs, its path, command line, parent, user and start time, and tabs for its loaded modules (DLLs), open files, network connections and child processes. The panel stays readable after the process exits.

### File details and signature

The process panel's **File** tab, and **File details** in the Drivers and Startup menus, show the executable's version resource (description, product, company, version, copyright, original name), architecture, size and dates, its **Authenticode signature** — signed, unsigned or invalid, with the signer and issuer, embedded or through a system catalog as most Windows files are — and its **SHA-256** on demand. **Look up on VirusTotal** opens VirusTotal's report for that hash (only the hash leaves the machine; nothing is uploaded) and **Search the web** searches the file name; both also sit in the process, driver and startup right-click menus. Revocation isn't checked online, so a check never waits on the network.

### Tables

Every table sorts and filters; most add a **Columns** picker, and an **export** button that saves the visible columns of the filtered rows to a CSV file (Excel-ready, with your locale's separator). Drag a column's edge to resize it, double-click it to reset; widths are remembered. Text cut off by a narrow column scrolls into view on hover. New processes are highlighted for a few seconds and ended ones linger struck through before leaving (can be turned off in Options).

### Process context menu

Right-click any process row — in Processes, the programs in Overview, the Network tables or the floating widget — for: **switch to** (brings an app's window to the front), **end process**, **end process tree**, **restart** (ends it and starts it again with the same command line and working folder; one that ran as administrator comes back as administrator after the UAC prompt; not offered for system processes other than Explorer, service hosts, Store apps or Chromium / Electron child processes), **suspend** or **resume** (whichever applies), **priority** (a submenu from realtime to low, current one checked), **set affinity** (a checkbox per logical processor, grouped by physical core and marked P / E on hybrid CPUs; it lasts until the process ends), **open file location**, and **copy**. Destructive actions and realtime priority ask for confirmation; failures surface as a toast without crashing the app.

Process rows also show state: a **Suspended** tag and a dimmed row when every thread of the process is suspended — by Ulexite, another tool or Windows itself — and **Not responding** when an app's window hangs. **New task** (next to the list/tree switch) opens a program, folder, document or web address like Windows' Run dialog, optionally as administrator; it runs from the window process, so what it opens never inherits the helper's admin rights.

### Network control

Connection rows add three actions on top of the process ones:

- **Close connection** — drops that single TCP connection without touching the process. Available for TCP over IPv4; Windows exposes no IPv6 equivalent, so those rows show it disabled.
- **Block the process's network** and **block remote IP** — block rules on the Windows Filtering Platform, applied from user mode with no kernel driver (the same mechanism [simplewall](https://github.com/henrypp/simplewall) uses). Blocking also closes the live TCP connections, because a filter is only consulted when a connection is established. WFP matches on the image path, so blocking a process blocks *every* instance of that executable.

Active rules appear in the Network section's **Rules** subtab and can be lifted there. They are deliberately temporary: Windows drops all of them when Ulexite exits, so a forgotten block can never leave an app offline.

Bandwidth limiting is out of scope — throttling packets requires a kernel-mode driver, which Ulexite does not install.

### Beyond the tabs

- **Floating widget & system tray** — an always-on-top translucent widget with live mini-cards and the process list, right-click menu included. Closing the main window minimizes to the tray; monitoring keeps running in the background.
- **Performance alerts** — a native Windows notification fires when CPU, RAM or disk stays above its threshold for ~15 s, naming the top consuming process. Thresholds are configurable per metric and alerts also work from the tray.
- **In-app updater** — checks for new releases and installs signed updates in place, preserving pins and settings.
- **Start with Windows** — optional autostart; when launched at sign-in, Ulexite starts minimized in the tray.
- **Replace Task Manager** — a switch in Options makes Ctrl+Shift+Esc, Task Manager in the taskbar menu and `taskmgr` open Ulexite on Processes (an Image File Execution Options `Debugger` value, written by the elevated helper; not in portable mode). Turning it off, or uninstalling, brings Windows Task Manager back, or the tool that replaced it before (Ulexite asks before taking its place). **Open** next to the switch starts Windows Task Manager even while it is replaced. If Ulexite ever fails to open, remove it by hand from an admin terminal:
  ```
  reg delete "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\taskmgr.exe" /v Debugger /f
  ```
- **Window** — it opens where it was, with the same size and maximized if it was; if that screen is gone, centered on the main one. Its buttons work like Windows' own, snap layouts included.
- **Side panel** — the button above Options opens it to show each section's name next to its icon and the full Ulexite logo; closed, it goes back to icons only. The choice is remembered.
- **Status bar** — a line at the bottom with processes, threads, handles, committed memory, uptime and whether monitoring runs with admin rights (it can be turned off in Options).
- **Search everything** — **Ctrl+K** (or the search field in the top bar) opens one search box over processes, services, connections (by IP or port), startup programs, drivers and installed programs. Two buttons go further on request: **Search loaded DLLs** lists every process that has a matching module loaded ("who uses this DLL"), and **Search open files** every process holding a matching file. Enter opens a process's details, or jumps to the section with the filter applied; **See all** does the same for a whole group.
- **Tables** — drag a column header to move it (a bar shows where it will land; Esc cancels), or use the arrows in **Columns**; the order is remembered per table along with visibility and widths, and **Reset** there puts all three back. Besides the CSV export, **Copy** puts the visible columns of the filtered rows on the clipboard as tab-separated text, which pastes as a table into Excel or a message. In Processes, an optional **Services** column lists the services each process hosts; **Go to service** in the process menu and **Go to process** in the service menu jump between them.
- **Debug log** — startup failures and crashes, from the window and the elevated helper, go to `ulexite.log` in the data folder; **Open folder** under Options → Advanced.
- **Global hotkey** — set one in Options (System Explorer used Ctrl+Alt+Insert) to show Ulexite from any app, or hide it when it is already in front.
- **Portable mode** — put an empty `ulexite.portable` file next to `ulexite.exe` (or launch with `--portable`) and every setting, the history, the statistics and WebView2's own data go to a `data` folder beside it, leaving nothing in `%LOCALAPPDATA%`. Updates and start with Windows are off in that mode, since both write outside the folder.
- **Appearance** — dark or light theme, or whichever Windows uses; the size of text and controls, from 90 to 125 %; and compact, normal or roomy table rows. **Always on top** keeps the main window over the others. All under Options → Appearance.
- **Options** — every preference in one place, split into categories (General, Appearance, Processes, Startup and Windows, Alerts, Program rules, MCP server, Advanced, About) with a search that looks through all of them (Ctrl+F, or just type): language, start with Windows, the global hotkey, the section shown at launch, refresh interval, table heatmap, core view, list or tree, the Apps / Background split and alert thresholds.
- **Bilingual UI** — Spanish and English; follows the system language unless you pick one.

### Command line

Ulexite runs as a single instance: launching it again brings the open window forward instead of starting a second copy (and a second UAC prompt). Options can be combined, and a later launch passes them on to the running instance:

| Option | Effect |
|---|---|
| `--tab <section>` | Open on a section: `overview`, `cpu`, `memory`, `disk`, `network`, `processes`, `services`, `startup`, `programs`, `drivers`, `history`, `stats`, `gpu`, `battery`, `hardware` or `options` |
| `--pid <n>` | Open the [detail panel](#process-details) of process `n` (a notice says so if no such process is running) |
| `--name <exe>` | Open that process's detail panel by name (`--name chrome`); with several matches, the process list filtered by it |
| `--path <file>` | Show which apps hold a file open: Disk → In use, filtered by that path |
| `--filter <text>` | Type `text` into the section's filter, e.g. `--tab services --filter spooler` |
| `--widget` | Show the floating widget |
| `--tray` | Start in the tray without showing the window (on a later launch: leave the window as it is) |
| `--minimized` | Show the window minimized on the taskbar |
| `--no-elevate` | Open without the UAC prompt; admin mode can still be enabled from the app (first launch only) |
| `--no-updates` | No update check and no update button, whatever Options says (first launch only) |
| `--mcp` | Run as an [MCP server](#ai-assistants-mcp) for an AI assistant, without a window |
| `--portable` | Keep all data in a `data` folder next to the exe (same as a `ulexite.portable` file there) |

For example, `ulexite.exe --tab processes` opens the process list, or switches the open window to it, and `ulexite.exe --pid 1234` shows the details of process 1234.

### AI assistants (MCP)

Ulexite includes an [MCP](https://modelcontextprotocol.io) server, so an assistant such as Claude can answer "what is slowing this PC down?" from live data: system summary, processes, connections, services, startup programs, event history, statistics, leak hints and program rules. **Options → MCP server** has the configuration for Claude Desktop and Claude Code ready to copy.

- With Ulexite open, the assistant reads what the window sees, admin data included. Otherwise the server measures on its own without admin rights, and the history, statistics, leak hints and rules are not available.
- What the assistant reads also reaches its provider. **Command lines** are left out unless you include them, because they can contain passwords or keys.
- **Actions** (end, suspend or resume a process, priority, efficiency mode, restart a service) are off by default. Once allowed, each request opens a dialog in Ulexite and is denied after 45 seconds without an answer. Windows processes and Ulexite itself are always refused, and requests are kept in the History.
- The server talks over standard input / output and a named pipe limited to your Windows account; it opens no network port.

### Elevation (UAC prompt)

The window itself runs unelevated; at startup Ulexite asks for elevation (UAC) to spawn a helper copy of the executable that does the monitoring and serves it over a named pipe. ETW-backed data — **per-process network traffic** and **per-file disk activity** — only appears with the elevated helper. If you decline the prompt, those two sections show a notice and the rest of the app works normally. Without it, **In use** only lists the files of your own processes.

The prompt can wait until you need it: turn off **Ask for admin rights at startup** in Options (or launch with `--no-elevate`) and Ulexite opens without UAC. An amber shield in the top bar and an **Enable admin mode** button in those notices then start the helper on the spot, without restarting the app. Suspending or ending protected system processes needs elevation too, as does everything under [Network control](#network-control): closing a connection and adding block rules both go through the elevated helper.

## Limitations

- GPU clocks, temperature, power and P-state are **NVIDIA only** (NVML); other adapters show usage and memory.
- Windows on another **virtual desktop** don't count toward the Apps group while you're on a different desktop: Windows hides them the same way it hides suspended apps.
- ETW features (per-process network, per-file disk) require running **as administrator**.
- **No bandwidth limiting.** Rate limiting means holding packets back, which only a kernel-mode driver can do; Ulexite blocks or allows, it does not throttle.
- Closing a single connection is **IPv4-only** — Windows ships no public IPv6 counterpart to `SetTcpEntry`. Block rules do cover IPv6.
- Block rules **do not survive a restart** of the app, by design.

## Credits and license

The libraries inside the program and their licenses are in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

ResmonX was created by [Zierchz](https://github.com/Zierchz), who wrote it up to version 0.9.0. Ulexite continues from there. ResmonX is under the MIT License, and its notice comes with Ulexite.

Ulexite is free to use but not open source: see its [license](LICENSE). Versions up to 0.12.0 were released under the MIT License and stay under it.
