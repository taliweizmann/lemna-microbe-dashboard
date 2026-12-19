# Lemna Microbe Dashboard

An interactive, single-file web application (`index.html`) designed for plant–microbe (*Lemna japonica*) co-cultivation experiments. It combines CFU data visualization, bacterial inoculum dilution calculations, back-calibration tools, and a multi-experiment preparation checklist backed by Excel (`TODO.xlsx`).

## Overview

The entire app runs client-side in the browser with no backend server required. It can be opened locally by double-clicking `index.html`, or hosted directly via **GitHub Pages** for easy sharing across the lab.

## Features

### 1. Experiment Results & Interactive Charts
* **Automatic Data Loading:** Automatically fetches `./CFU.xlsx` from the same repository folder when hosted on GitHub Pages (falls back gracefully to built-in sample data if opened locally without a server).
* **Upload & Version Management:** Upload new Excel (`.xlsx`, `.xls`) or CSV files at any time. Switch between uploaded file versions (`v1`, `v2`, ...) and workbook sheets (`Sheet` selector).
* **Smart Filtering:** Filter dynamically by bacterial strain (`strand`), `sample origin` (`plant`, `exudate`, `onlyBact` — automatically normalized for case consistency), time point (`T0`, `T10`, `T13`), and biological replicate (`SET`). Non-numeric entries such as `smear` are automatically excluded from logarithmic plots.
* **Multiple Chart Modes:**
  * **Separate Bar per SET (Default):** A single unified log-scale bar chart showing a separate bar for every `SET` replicate, colored by `sample origin` (`plant`, `exudate`, `onlyBact`), shaded/hatched by time point (`T0`, `T10`, `T13`), and labeled by `SET`.
  * **Median by Strain & Sample Origin:** Grouped log-scale bar chart comparing median bacterial counts.
  * **Time-Series Dynamics (`T0 → T10 → T13`):** Line chart tracking median bacterial growth over time per sample origin.
* **Export:** Download the current chart as a **PNG** image or export the filtered dataset as a **CSV** file.

### 2. Dilution Prep & Back-Calibration Calculators
* **Serial Dilution Calculator:** Computes the minimum number of 1:10 dilution tubes required (using a configurable minimum pipetting volume, defaulting to `20 µL`) based on calibration `Del`, `CFU`, `Test OD`, current measured `OD`, and target bacterial count per Erlenmeyer flask. Displays the exact final **Inoculum Vol (µL)**.
* **Back-Calibration Calculator:** Accepts two replicate colony counts, calculates the average CFU and correction factor relative to a target of `100` colonies, and recommends updated calibration values (`Del` and `CFU`) for future experiments.

### 3. Multi-Experiment Prep To-Do List (`TODO.xlsx`)
* **Excel-Backed Storage:** Automatically loads `./TODO.xlsx` from the repository on GitHub Pages, where **each sheet represents one experiment**.
* **Multiple Concurrent Experiments:** Create, switch between, and delete multiple experiments simultaneously.
* **Automatic Date Calculation:** Selecting the Day 0 start date automatically computes the exact calendar dates for **Day 0**, **Day 10**, and **Day 13**.
* **Day-by-Day Task Breakdown:**
  * **Day 0:** Ordering/drying/labeling plates, autoclaving small tubes, preparing filtered PBS tubes (small & 50 mL), refreshing duckweed, refreshing bacteria for inoculation (Round 1 & Round 2), preparing/autoclaving Hoagland Erlenmeyer flasks, and labeling Erlenmeyer flasks (plant & bacteria).
  * **Day 10:** Plate & PBS tube prep tasks + preparing/autoclaving 25% Hoagland medium Erlenmeyer flask.
  * **Day 13:** Plate & PBS tube prep tasks + labeling 50 mL collection tubes (`exud`, `filtered exud`, `plant`, `filtered bact`).
* **Local Persistence & Sharing:** Progress is saved automatically in the browser (`localStorage`). To share updated checklists with others, click **Export updated `TODO.xlsx`** and replace `TODO.xlsx` in the repository.

## Repository Structure

```text
lemna-microbe-dashboard/
├── index.html   # Complete self-contained web application (HTML, CSS, JS)
├── CFU.xlsx     # Default lab dataset loaded automatically on GitHub Pages
├── TODO.xlsx    # Multi-experiment checklist workbook (one sheet per experiment)
└── README.md    # Project documentation
```

## Live Demo
Open the dashboard directly in your browser via GitHub Pages:
[https://taliweizmann.github.io/lemna-microbe-dashboard/](https://taliweizmann.github.io/lemna-microbe-dashboard/)

## Tech Stack
* **Frontend:** HTML5, Vanilla JavaScript (ES6+), CSS3
* **Styling & UI:** [Tailwind CSS](https://tailwindcss.com/) (CDN)
* **Data Visualization:** [Chart.js](https://www.chartjs.org/) (v4.4.4) with custom Canvas hatch patterns
* **Excel / CSV Parsing:** [SheetJS (`xlsx`)](https://sheetjs.com/) (v0.20.3)
* **Persistence:** Browser `localStorage`
* **Hosting:** GitHub Pages

