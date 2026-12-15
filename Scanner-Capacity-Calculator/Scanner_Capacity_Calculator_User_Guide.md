# Scanner Capacity Calculator — User Guide

**Version 1.3**

The Scanner Capacity Calculator is a planning tool that helps you estimate how many Qualys scanner appliances you need to scan your environment within a given time window. It supports Vulnerability Management (VM), Policy Compliance (PC), PCI DSS compliance (PCI), Network Map (MAP), and Web Application Scanning (WAS) scan types.

---

## Table of Contents

1. [Getting Started](#1-getting-started)
2. [Quick Start: Basic Workflow](#2-quick-start-basic-workflow)
3. [Input Reference](#3-input-reference)
   - [Scan Configurations](#31-scan-configurations)
   - [Scanner Appliance Configuration](#32-scanner-appliance-configuration)
   - [Scan Performance Settings](#33-scan-performance-settings)
4. [Understanding the Results](#4-understanding-the-results)
   - [Scanner Capacity & Scanning Strategy](#41-scanner-capacity--scanning-strategy)
   - [Parallelism Tradeoff Table](#42-parallelism-tradeoff-table-vm--pc--pci)
   - [Scan Time Planner](#43-scan-time-planner)
   - [Smart Recommendations](#44-smart-recommendations)
   - [Using Your Own Scan Speed](#45-using-your-own-scan-speed)
5. [Exporting Results](#5-exporting-results)
6. [Best Practices](#6-best-practices)
7. [Key Concepts](#7-key-concepts)
8. [Frequently Asked Questions](#8-frequently-asked-questions)
9. [Disclaimer](#9-disclaimer)

---

## 1. Getting Started

The Scanner Capacity Calculator is a single-page web application — no installation, no server, and no internet connection required. All styling and Excel-export libraries are bundled in the `assets/` folder next to the HTML file.

**To open the tool:**

- **Option A:** Double-click `scanner-capacity-calculator.html` to open it directly in your default browser.
- **Option B:** Serve it locally:
  ```bash
  python3 -m http.server 8765
  ```
  Then visit `http://localhost:8765/scanner-capacity-calculator.html` in your browser.

The tool works in any modern browser (Chrome, Firefox, Safari, Edge). No data leaves your machine — all calculations run in the browser.

---

## 2. Quick Start: Basic Workflow

Follow these steps to get a scanner sizing estimate in under a minute:

1. **Select your Scan Type** — Click one of the five buttons at the top: **VM**, **PC**, **PCI**, **MAP**, or **WAS**.

2. **Enter your workload:**
   - For **VM / PC / PCI**: Enter the number of **Alive IPs to Scan in Parallel** (total target IPs in scope).
   - For **MAP / WAS**: Enter the **Number of MAP Jobs** or **Number of WAS Jobs** (one job per target subnet, domain, or web app).

3. **Choose your Scanner Type** — Select from the dropdown:
   - Virtual / Container (Internal)
   - Virtual Perimeter
   - Physical — 6120-B1 (NVXE)
   - Physical — 6120-A1 (NVX)

4. **Set scanner specs** (virtual scanners only):
   - **vCPUs** and **Memory (GB)** — use the sliders or type directly.
   - **Base CPU Speed (MHz)** — enter your hypervisor's per-core clock speed.
   - **Hyperthreading / SMT** — check the box if HT is enabled on your VM.

5. **Review the results** — The right panel updates automatically:
   - The large blue card shows your **scanner count** and **parallelism tradeoff table**.
   - For MAP/WAS, a single scanner count and estimated duration are shown.

6. **Optional — Plan for a time window:**
   - The **Scan Time Planner** is always visible below the tradeoff table and prompts you for what to fill in.
   - Enter a **Desired Scan Duration** (e.g., 10 hours for an overnight window) to see how many scanners each spec needs.
   - Enter your **Scanner Pool Size** to see how long the scan takes with your current pool, per spec.

7. **Export** — Click **Download (.xlsx)** or **Download (.csv)** to save the full results.

---

## 3. Input Reference

### 3.1 Scan Configurations

| Input | Description | Applies To | Default |
|---|---|---|---|
| **Scan Type** | Select the type of Qualys scan you are planning | All | VM |
| **Alive IPs to Scan in Parallel** | Total alive target IPs to scan. Obtain from a MAP scan or network ping sweep. | VM, PC, PCI | 3,000 |
| **Number of MAP Jobs / Number of WAS Jobs** | Total number of MAP or WAS jobs (one per target subnet, domain, or web app). The field is labelled to match the selected scan type. | MAP, WAS | 10 |
| **Concurrent Scans and Maps** | Maximum number of VM/PC/MAP scan jobs that can run simultaneously across all scanners. This is a backoffice setting in your Qualys subscription. Since each scanner runs one slice per job, this also caps how many slices each scanner can process in parallel. | VM, PC, PCI, MAP | 100 |
| **Concurrent WAS Scans** | Maximum number of WAS scan jobs running simultaneously across all scanners. This is a backoffice setting. | WAS | 10 |
| **Desired Scan Duration** | How long you have to complete the scan. Enter in days, hours or minutes using the toggle. Fills in the Scan Time Planner's scanner counts. | All (optional) | — |
| **Scanner Pool Size** | Your current scanner count. Shows how long the scan takes with your pool at each spec in the Scan Time Planner. | All (optional) | — |
| **Avg Scan Time per Host** (MAP/WAS: **Avg Time per MAP / WAS Job**) | Your own measured time per round (or per job), entered in minutes, hours or days using the toggle, for when real scans run slower or faster than the defaults. Every duration uses it. Includes a **Work it out from a past scan** helper. See [Using Your Own Scan Speed](#45-using-your-own-scan-speed). | All (optional) | Built-in average for the scan type |

#### Scan Type Details

- **VM (Vulnerability Management)** — Host-based vulnerability scan. Uses target IP count. Average round time: ~7.5 minutes.
- **PC (Policy Compliance)** — Policy compliance scan. Uses target IP count. Scanning one IP costs 4 capacity units (VM/PCI cost 2), so a slice costs twice as much as a VM slice of the same size. Average round time: ~7.5 minutes.
- **PCI (PCI DSS Compliance)** — PCI compliance scan. Uses target IP count. Same per-IP cost as VM but significantly longer per-burst time (~60–120 minutes vs. 5–10 minutes for VM/PC).
- **MAP (Network Map)** — Discovery / network mapping scan. Uses job count instead of IPs. Average time: ~25 minutes per job.
- **WAS (Web Application Scanning)** — Web application scan. Uses job count. Average time: ~10 minutes per job.

These average times are built-in defaults. If your scans run slower or faster, enter your own in **Avg Scan Time per Host** (see [Using Your Own Scan Speed](#45-using-your-own-scan-speed)).

---

### 3.2 Scanner Appliance Configuration

| Input | Description | Applies To | Default |
|---|---|---|---|
| **Scanner Type** | Type of scanner appliance | All | Virtual / Container (Internal) |
| **External Scanners to Use** | Maximum number of Virtual Perimeter scanners in your pool. Recommendations will not exceed this count. | Perimeter only | 40 |
| **Base CPU Speed (MHz)** | Clock speed of a single CPU core as seen by the scanner. Check your VM's CPU spec in your virtualization platform (VMware, AWS, Azure, etc.) or scanner boot logs. Typical range: 2,500–2,900 MHz. | Virtual scanners | 2,600 MHz |
| **Hyperthreading / SMT** | When enabled, a 40% penalty (x3/5) is applied to the effective CPU speed. HT is auto-detected by the scanner daemon at boot. Check your VM's CPU spec or scanner boot logs to confirm. | Virtual scanners | Off |
| **vScanner CPUs** | Number of virtual CPUs allocated to the scanner (1–32) | Virtual scanners | 4 (Perimeter: 8) |
| **vScanner Memory (GBs)** | RAM allocated to the virtual scanner (2–64 GB) | Virtual scanners | 8 GB (Perimeter: 16 GB) |

#### Scanner Type Details

- **Virtual / Container (Internal)** — VM-hosted internal scanner. A 40% virtual penalty (x3/5) is applied to the estimated capacity, on top of the 40% Hyperthreading/SMT penalty when HT is enabled.
- **Virtual Perimeter** — VM-hosted perimeter scanner for external scanning. No hypervisor penalty. Minimum 8 vCPU / 16 GB RAM. Pool size is capped by the **External Scanners to Use** setting.
- **Physical 6120-B1 (NVXE)** — Fixed hardware appliance with 1,245 capacity units. CPU and RAM inputs do not apply.
- **Physical 6120-A1 (NVX)** — Fixed hardware appliance with 1,040 capacity units. CPU and RAM inputs do not apply.

#### CPU : RAM Sizing Reference

Pick the ratio by workload, not just scale. Examples below use a 4 vCPU scanner (8 vCPU for Virtual Perimeter, which has an 8 vCPU minimum).

| Load Type | vCPUs | RAM | Ratio |
|---|---|---|---|
| Standard, uniform load | 4 (8 for Perimeter) | 8 GB (16 GB for Perimeter) | 1:2 |
| Medium–high load, WAS scans | 4 (8 for Perimeter) | 12 GB (24 GB for Perimeter) | 1:3 |
| Heavy web pages, very large jobs (full port range, max QIDs) | 4 (8 for Perimeter) | 16 GB (32 GB for Perimeter) | 1:4 |

> **Guidance:** use **1:2** for standard, uniform load. Move to **1:3** for medium–high load or WAS scans, and **1:4** for heavy web pages or very large jobs with a full port range and max QIDs. If you observe high memory usage, system locks, or swapping at 1:2, follow the 1:3 or 1:4 recommendation instead.

#### Disk Recommendation

The default disk size works for most small to medium scans. For large or frequent scans, provision at least **100 GB**. If you encounter "disk full" errors, increase disk allocation. **Disable the Debug Scan setting** in the Qualys portal before scheduling scans — it dramatically inflates disk usage and can render a scanner unusable.

---

### 3.3 Scan Performance Settings

These settings correspond to your **Option Profile** in the Qualys platform.

| Input | Description | Default |
|---|---|---|
| **Parallel Host Scans per Scanner per Slice (P)** | Number of target IPs scanned concurrently within one slice. A slice covers P x scaling IPs and costs P x scaling x per-IP cost capacity units. Set in Scan Performance settings in your Option Profile. Range: 1–50. | 30 |
| **Parallel ML Scaling** | When ON, the Qualys ML engine spawns 3x P parallel processes per scanner, so each slice covers 3x as many IPs and costs 3x as much capacity. Match this to your Option Profile setting. | OFF |

> **Tip:** P is the primary driver of slice and job math. Avoid extreme values (e.g., 50) unless scanners are well-resourced and the network can handle it. A value of 30 is a good default when alive IPs exceed 30.

---

## 4. Understanding the Results

The right panel updates in real time as you change inputs. Here is what each section means:

### 4.1 Scanner Capacity & Scanning Strategy

The large blue card at the top of the results panel is the primary output. It shows:

- **Scanner Capacity** — The capacity units of a single scanner, derived from CPU MHz x memory x penalty factors (virtual penalty, HT penalty).
- **Max Slices in Parallel / Scanner** — How many scan slices a single scanner can run concurrently = floor(scanner capacity / slice cost), rounded down because a scanner only accepts whole slices. Driven by scanner capacity, CPU speed, P and ML Scaling, then capped by the Concurrent Scans and Maps limit. If it is 0, the spec is too low for the chosen P.
- **Total Slices** — Total slices required to cover all target IPs = ceil(Target IPs / (P x scaling)), where scaling is 3 with Parallel ML Scaling ON and 1 otherwise. This is the total unit of work distributed across the scanner pool.

### 4.2 Parallelism Tradeoff Table (VM / PC / PCI)

For VM, PC, and PCI scans, the card displays a **four-row tradeoff table** showing different strategies for completing your workload. Each row represents a different balance of speed vs. scanner count:

| Strategy | Description |
|---|---|
| **Fastest** | Full pool, completes in 1 burst. Maximum scanners, minimum duration. |
| **Balanced** | 75% of the full pool. Good middle ground. |
| **Economical** | 50% of the full pool. Fewer scanners needed. |
| **Minimal pool** | 25% of the full pool. Lowest scanner footprint, longest duration. |

Each row shows:

- **Scanners (max parallel)** — Maximum scanners running in parallel for this strategy.
- **Jobs to Create** — Minimum number of scan jobs to create to achieve this strategy's stated duration. Because a scanner runs one slice per job at a time, splitting your scan into more jobs lets each scanner work on more slices in parallel. This value is capped by the Concurrent Scans and Maps limit.
- **Slices/Burst** — Number of slices processed in each burst (parallel wave).
- **Bursts** — Number of bursts needed = ceil(Total Slices / (Scanners x Max Slices per Scanner)).
- **Est. Duration (split into jobs)** — Bursts x average time per burst (~5–10 min for VM/PC, ~60–120 min for PCI, or your own Avg Scan Time per Host as a single value), assuming the scan is split into the Jobs to Create shown. Durations roll up to **days** once they reach 24 hours (e.g. "2 days 18 hr") instead of showing a long hour count, everywhere a duration is shown or exported.
- **If left as 1 job** — Duration for the same scanner count if the scan is **not** split: each scanner takes one slice at a time and the rest queue, so bursts = ceil(Total Slices / Scanners). Compare with the split column to see what splitting saves.

> **Important:** You don't necessarily need the top number. These rows show how many scanners you need at different levels of parallelism. Fewer scanners work fine if you spread jobs across multiple scan windows.

For **MAP / WAS** scans, a single scanner count is shown instead of the tradeoff table, along with an estimated duration based on average time per job (~25 min/job for MAP, ~10 min/job for WAS, or your own Avg Time per MAP / WAS Job).

### 4.3 Scan Time Planner

The Scan Time Planner is always visible inside the blue card. Until you enter a **Desired Scan Duration** or a **Scanner Pool Size**, it shows the standard specs with their Max Jobs and a prompt (with shortcut buttons) telling you what to fill in; the two input fields also pulse once when the page loads. Once you enter either value it becomes a full comparison table across standard scanner specs plus your current configuration.

**Columns:**

| Column | Description |
|---|---|
| **Spec** | Scanner specification tier (4 vCPU / 8 GB, 4 vCPU / 16 GB, 8 vCPU / 16 GB, 8 vCPU / 32 GB, then Your Config). |
| **Max Jobs** | Effective max slices per scanner at this spec = floor(capacity / slice cost), after the Concurrent Scans and Maps cap. "too low" means the spec's capacity is below the cost of a single slice at your P. |
| **Rounds** | How many rounds the scan would take at this spec tier with your current pool. VM/PC/PCI cells show two values: **split** (scan divided into several jobs, each scanner runs up to Max Jobs slices in parallel) and **1 job** (one large job, one slice per scanner at a time). |
| **Scanners Needed** | Minimum scanner count needed to meet your Desired Scan Duration at this spec, for both split and 1 job. (Only shown when a duration is set.) A small "max" badge marks counts capped at External Scanners to Use. |
| **Est. Duration** | Rounds x the predefined average time for the scan type (or your own Avg Scan Time per Host), shown for both split and 1 job. When a Desired Scan Duration is set, this is the time at the scanner count each spec needs; the **Your Pool** column shows the time with your actual pool for every row (check mark = enough, +N = scanners short). |
| **vs Current** | Percentage faster (green) or slower (red) relative to your current config row. |

**How to use it:**

1. Enter a **Desired Scan Duration** (e.g., 2 days for a weekend window, 10 hours for an overnight window, or 60 minutes for a short batch).
2. Optionally enter your **Scanner Pool Size** to see how your current pool compares.
3. Review the table to find the spec and scanner count that meets your window.
4. Read the **Smart Recommendations** below the table for specific actions.

> **split vs 1 job:** VM/PC/PCI cells show two lines. *split* assumes the scan is divided into several jobs so each scanner runs up to Max Jobs slices in parallel. *1 job* assumes one large job: each scanner takes one slice at a time and the rest queue, even if capacity is free. With 1 job a bigger spec does not shorten the scan; only more scanners or fewer, larger slices (higher P) do.

> **View switch (Both / Split into jobs / Single job):** the switch above the table chooses what is shown. **Single job** treats your whole list of alive IPs as one job: the Max Jobs column becomes "Slices / scanner" (always 1) and the scanner counts, durations and recommendations are sized only for that case, with no max-job suggestion. In the Both and Split views, an info note below the table summarises the one-job scenario: how many slices the list becomes, how many scanners are needed for your goal, and how long your pool would take. The CSV/XLSX exports always include both cases.

> **Note:** The Concurrent Scans and Maps limit caps Max Jobs per scanner. Once a spec reaches that cap, a larger spec will not reduce time further until you raise the limit or add scanners. A note appears in the table when this cap is the bottleneck.

### 4.4 Smart Recommendations

When you set both a Desired Scan Duration and a Scanner Pool Size, the planner assesses your current spec against the goal and offers clear, actionable options:

- **Pass / Short verdict** — Indicates whether your current setup meets the goal. If short, it states how many scanners short you are at your current spec.
- **Add scanners** — Minimum extra scanners of your current spec needed to meet the goal (capped at External Scanners to Use for Perimeter scanners).
- **Upgrade spec** — Smallest standard tier that meets the goal with your existing pool count.
- **Split the target list** — Break the scan into smaller target lists to fit the window without changing scanners.
- **Enable ML Scaling (x3)** — Makes slices 3x larger (about 3x fewer slices): up to 3x fewer rounds for a single large job, a small gain when the scan is already split into jobs.
- **Increase P** — Larger slices mean fewer slices, which cuts the scanners needed when the scan runs as one large job; it barely changes the count when already split into jobs.
- **Goal shorter than one round** — The goal can't be met; the table shows the minimum scanners for a single round and says so.
- **Spec "too low"** — The spec's capacity is below the cost of one slice at your P; use a larger spec or lower P.

### 4.5 Using Your Own Scan Speed

The built-in times assume standard option profiles and normal network conditions. If your scans are consistently slower (slow or filtered networks, large port lists, authenticated scans) or faster, the default estimates won't match what you see. Enter your own time in **Avg Scan Time per Host** (for MAP/WAS: **Avg Time per MAP Job** / **Avg Time per WAS Job**), using the min / hr / day toggle next to the field:

- **Every duration uses it:** the main card, the Parallelism Tradeoff table, the Scan Time Planner and the CSV/XLSX exports. Labels show **(your value)** instead of **(default)**, and ranges such as "5–10 min per burst" become a single value.
- **Scanner counts from capacity don't change.** What changes is how long each round takes, and therefore how many scanners the planner needs to fit your Desired Scan Duration.
- **It's kept per scan type**, so a VM value doesn't carry over to PCI or MAP. **Use default** clears it.

**What to enter.** How long one host typically takes to finish scanning. All hosts in a slice are scanned in parallel, so this is the time per round. Do **not** divide the total scan time by the number of IPs: 3,000 IPs scanned in 10 hours is not "12 seconds per host", because the hosts were scanned in parallel.

**Work it out from a past scan.** If you only know how long a real scan took, open **Work it out from a past scan** and enter:

| Field | Meaning |
|---|---|
| Alive IPs scanned (MAP/WAS: jobs run) | Size of the past scan |
| Jobs it ran as | 1 if it was one large job, or the number of jobs it was split into (VM/PC/PCI only) |
| Scanners used | Scanners that took part |
| Actual duration | Days, hours and minutes it took |

The tool works out how many rounds that scan needed with its own model and divides the duration by them:

- VM/PC/PCI: rounds = ceil(slices ÷ (scanners x slices per scanner)), where slices per scanner = the smallest of the jobs it ran as, the spec's Max Jobs and Concurrent Scans and Maps.
- MAP/WAS: rounds = ceil(jobs ÷ scanners), one job per scanner at a time.

Click **Use this value** to apply the result. The helper assumes the past scan used the same P, ML Scaling and scanner spec as currently entered, so set those to match the past scan first.

**Example.** VM, 3,000 alive IPs, P=30, ML Scaling OFF, 4 vCPU / 8 GB: the scan is 100 slices. It ran as 1 job on 2 scanners and took 10 hours, so it needed 100 ÷ 2 = 50 rounds, or about **12 min per round**. With 12 min per round, a 10-hour goal is 50 rounds: as one large job you need 2 scanners, split into jobs 1 Small scanner is enough. With a pool of 3, the scan takes about 6 hr 48 min as one job and about 1 hr 24 min split into jobs.

---

## 5. Exporting Results

You can export the full calculation results for reporting, sharing, or record-keeping:

- **Excel (.xlsx)** — Click the **Download (.xlsx)** button to export a formatted spreadsheet with all inputs, the parallelism tradeoff table, spec comparison, and Scan Time Planner data.
- **CSV** — Click the **Download (.csv)** button to export the same data in comma-separated format.

The export includes:
- All input values at the time of export
- The complete tradeoff table (VM/PC/PCI) or scanner count (MAP/WAS)
- Scan Time Planner tables (when a Desired Scan Duration and/or Scanner Pool Size is set), with both split-into-jobs and 1-job columns

The on-screen Smart Recommendations text is not included in the exports.

---

## 6. Best Practices

### Spread the Load Across Scan Windows

The scanner count shown represents the minimum needed for **maximum parallelism in one pass**. For better cost-efficiency:

- Spread jobs across **2–3 scheduled scan windows** per day or across the week.
- The same smaller pool of scanners covers your full target set across multiple windows.
- Fewer scanners running longer is often more sustainable than many scanners peaking simultaneously.

### Keep Your Scanner Pool Uniformly Sized

All scanners in a pool should have the **same vCPUs, RAM, and type** (all virtual or all physical). Mixed-spec pools create:
- Uneven capacity distribution
- Wasted scan slots
- Unpredictable scan times — the weakest scanner becomes the bottleneck

### Avoid a Single Oversized Job

A single oversized job forces all slices through one queue. Instead, **create multiple medium-to-large jobs** sized to match your scanner count. Each scanner handles one slice per job at a time, so more jobs = more parallel throughput.

### Right-Size Your Scanners

- **CPU is usually the bottleneck.** Ensure adequate vCPUs and CPU speed.
- Pick the CPU:RAM ratio by workload: **1:2** for standard, uniform load; **1:3** for medium–high load or WAS scans; **1:4** for heavy web pages or very large jobs (full port range, max QIDs). If you see high memory usage, system locks, or swapping, move from 1:2 toward 1:3 or 1:4.
- For large enterprise environments or sustained high load, consider **16 vCPUs / 32 GB RAM**.
- Provision at least **100 GB disk** for large or frequent scans.

### Match Option Profile Settings

Ensure the values you enter for **Parallel Host Scans (P)** and **Parallel ML Scaling** match what is actually configured in your Option Profile in the Qualys platform. Mismatched values will produce inaccurate estimates.

---

## 7. Key Concepts

### Slice

A scan job is divided into one or more **slices**, each covering up to **P x scaling** target IPs (scaling = 3 with Parallel ML Scaling ON, otherwise 1). All IPs in a slice are scanned in parallel.
- Total slices = ceil(Target IPs / (P x scaling))
- Slice cost = P x scaling x per-IP cost (VM/PCI = 2, PC = 4). A scanner accepts a whole slice only if its capacity covers the slice cost, so max slices per scanner = floor(capacity / slice cost).
- Each slice is dispatched to a scanner as a unit of work

### Job

A **job** is a configured scan in the Qualys portal (target list + scan profile). A job dispatches **one slice per scanner at a time**. To run more slices in parallel on the same scanner, split large jobs into multiple smaller jobs.

### Round

A **round** is one parallel wave of slice execution across the entire scanner pool.
- Rounds (scan split into jobs) = ceil(Total Slices / (Scanners x Max Slices per Scanner))
- Rounds (one large job) = ceil(Total Slices / Scanners)

### Burst

A **burst** is one pass where all scanners process their assigned slices in parallel. When all slices fit in one burst, all target IPs are being scanned simultaneously.
- Bursts = ceil(Total Slices / (Scanners x Max Slices per Scanner))

### Concurrent Jobs Cap

Since a scanner runs one slice per job, the effective max slices per scanner = min(capacityMaxJobs, ConcurrentScansAndMaps). When the limit is below what the hardware could run, a bigger spec will not reduce time — only raising the limit or adding scanners helps. WAS uses the Concurrent WAS Scans limit instead.

### Capacity Units

Scanner capacity is estimated from hardware specs:
- **Virtual Internal:** CPU MHz x vCPUs x RAM factor x virtual penalty (0.6) x HT penalty (0.6 if enabled)
- **Virtual Perimeter:** CPU MHz x vCPUs x RAM factor (no virtual penalty)
- **Physical 6120-B1 (NVXE):** Fixed at 1,245 units
- **Physical 6120-A1 (NVX):** Fixed at 1,040 units

Slice cost = P x scaling x per-IP cost (VM/PCI = 2, PC = 4); these per-IP costs are fixed. Scanner capacity is measured in these cost units, not in IPs: capacity 300 fits a slice cost of up to 300 (150 IPs for VM).

---

## 8. Frequently Asked Questions

**Q: Do I need to install anything?**
No. Open `scanner-capacity-calculator.html` in any modern browser — no installation, no server, no internet connection required. Keep it in the same folder as the `assets/` folder and `product.png`, which it loads locally.

**Q: Are the estimates accurate?**
The estimates are ballpark figures based on standard Qualys scan profile settings, recommended scanner sizing, and normal target network conditions. They assume this is the only scan running on the scanner. Actual duration varies with open ports, scan settings, authentication, network response, and vulnerability count. Always validate with a pilot scan before production rollout.

**Q: Where do I find my CPU speed and Hyperthreading status?**
Check your VM's CPU spec in your virtualization platform (VMware, AWS, Azure, Oracle Cloud, etc.). Both values are also visible in the scanner's boot logs — no scanner deployment needed to check them.

**Q: What is the Concurrent Scans and Maps setting?**
This is a backoffice setting in your Qualys subscription that limits how many VM/PC/MAP scan jobs can run simultaneously across all scanners. It also caps how many slices each scanner can process in parallel. Contact your Qualys subscription administrator if you need this value adjusted.

**Q: The planner says I need more scanners than I have. What should I do?**
The Smart Recommendations section will suggest one or more of the following:
1. **Add more scanners** at your current spec.
2. **Upgrade** to a larger scanner spec (more vCPUs / RAM).
3. **Split your target list** into smaller scans spread across multiple windows.
4. **Enable Parallel ML Scaling** (x3) if your scanners are adequately sized.

**Q: Why does a larger scanner spec stop helping after a certain point?**
The Concurrent Scans and Maps limit caps how many jobs (and therefore slices) each scanner can run in parallel. Once a spec reaches that cap, upgrading further will not reduce scan time — only raising the limit or adding more scanners will help. Also, if the scan is left as one large job (1 slice per scanner at a time), spec size does not matter at all; split the scan into several jobs to benefit from larger specs.

**Q: Can I use this tool for Perimeter (external) scanning?**
Yes. Select "Virtual Perimeter" as the scanner type. The tool applies a pool cap based on your External Scanners to Use setting, and recommendations will not suggest exceeding that count.

**Q: Does the tool work offline?**
Yes. The page and everything it needs (styles and the Excel-export library) are stored locally in the `assets/` folder, so it works with no network connection. All calculations run in your browser and no data is sent to any server.

---

## 9. Disclaimer

All outputs are **ballpark estimates** based on standard scan profile settings, recommended scanner sizing, and normal target network conditions — with the assumption that this is the only active scan on the scanner. A concurrent scan on the same scanner will reduce throughput.

Actual performance also varies by:
- Network topology and firewall rules
- Host responsiveness and connectivity
- Hypervisor resource contention
- Scan option profile settings (port range, authenticated vs. non-authenticated)
- Number of vulnerabilities to detect and process

**Always validate with a pilot scan before production rollout.**

---

*For questions or assistance with scanner sizing, configuration, or diagnosing performance issues, contact **Qualys Support** at [qualys.com/support](https://www.qualys.com/support/).*
