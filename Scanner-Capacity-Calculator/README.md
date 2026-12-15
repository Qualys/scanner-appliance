# Scanner Capacity Calculator

A single-page tool that estimates **how many Qualys scanners you need** and **how long a scan will take**, based on your workload, scanner specs and scan settings.

Everything runs in your browser: no installation, no server, no internet connection, and no data leaves your machine.

## Getting started

1. Keep this folder together (the page needs the `assets/` folder and `product.png` next to it).
2. Open `scanner-capacity-calculator.html` in any modern browser (Chrome, Firefox, Safari, Edge).
3. Choose a **scan type** (VM, PC, PCI, MAP or WAS) and enter your workload: alive IPs for VM / PC / PCI, or the number of jobs for MAP / WAS.
4. Describe your scanner (type, vCPUs, memory, CPU speed) and set **Parallel Host Scans (P)** and **Parallel ML Scaling** to match your Option Profile.
5. Read the results on the right. Optionally enter a **Desired Scan Duration** and/or your **Scanner Pool Size** to fill in the **Scan Time Planner**. If your real scans run slower than the estimates, enter your own **Avg Scan Time per Host** (or work it out from a past scan).
6. Download the results as **Excel (.xlsx)** or **CSV** if you want to keep or share them.

Need help? Click **Help & Guide** (top right) for a built-in guide, or read `Scanner_Capacity_Calculator_User_Guide.md` for the full reference.

## What you get

- **Scanner count and parallelism tradeoff** (VM / PC / PCI): four strategies from fastest to smallest pool, each showing the scanners, jobs to create and estimated duration. Every estimate is shown two ways: with the scan **split into several jobs**, and with the whole list left as **one job**.
- **Scan Time Planner**: for a time window and/or your existing scanner pool, shows which scanner spec and count meets the window, how long your current setup will take, and what to change if it falls short.
- **MAP / WAS estimate**: scanner count and a ballpark duration based on the number of jobs.
- **Export**: all inputs and planner tables to Excel or CSV.

## What's in this folder

| File | Purpose |
|---|---|
| `scanner-capacity-calculator.html` | The calculator (open this file) |
| `assets/` | Styles and the Excel-export library, bundled so the tool works offline |
| `product.png`, `qg_logo_iPhone.png` | Branding images |
| `Scanner_Capacity_Calculator_User_Guide.md` | Full user guide |
| `README.md` | This file |

## Please note

Results are **ballpark estimates** based on standard Qualys scan profile settings, recommended scanner sizing and normal target network conditions, and they assume **this is the only scan running on the scanner**. A concurrent scan on the same scanner reduces throughput. Actual duration also varies with open ports, scan settings (port range, authenticated vs. non-authenticated), target network connectivity and the number of vulnerabilities to process. Always validate with a pilot scan before production rollout.

If you are changing or building on the tool, see `DEVELOPMENT.md` in the source repository (it is not part of the release package).
