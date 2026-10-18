# 🍁 Maple Toolkit

Welcome to the **Maple Toolkit** documentation! Maple Toolkit is a lightweight, high-performance web application designed for Canadians, featuring financial calculators, an Ontario tax & grocery tracking hub, and live national news & market feeds.

---

## 📱 Core Features

### 🧮 1. Canadian Calculators & Tools
* **Unit Converter:** Seamlessly convert metrics across Length, Mass, Volume, Temperature, Speed, Fuel Economy (`L/100 km` ↔ `mpg`), and Area.
* **Sales Tax Estimator:** Automatically calculate federal (GST) and provincial sales taxes (PST/HST/QST) across all 10 provinces and 3 territories[cite: 1].
* **Tip & Split:** Split bills instantly with customizable tipping percentages[cite: 1].
* **Mortgage Payment:** Calculated using Canadian semi-annual compounding standards ($i = (1 + r/200)^{1/6} - 1$)[cite: 1].
* **Income Tax Estimator:** Federal and provincial income tax bracket calculations[cite: 1].
* **TFSA Growth Calculator:** Long-term portfolio and tax-free compound growth model[cite: 1].

---

### 🛒 2. Ontario Tax & Shopping Hub
* **Smart Tax Classification:** Automatically detects items added to your cart and applies the appropriate tax tier under Ontario law[cite: 1]:
  * **13% HST:** General merchandise, alcohol, snacks, soft drinks, prepared meals[cite: 1].
  * **5% GST:** Books, children's clothing, diapers, car seats[cite: 1].
  * **0% (Zero-Rated):** Basic groceries (bread, milk, eggs, fresh produce, meat, fish)[cite: 1].
* **Budget Tracking:** Set custom budgets with live visual alerts (Ok, Low, Over Budget)[cite: 1].
* **Local Persistence:** Carts and budgets are automatically saved locally[cite: 1].

---

### 🇨🇦 3. Canada Hub & Live Feeds
* **National Statistics:** Fast overview of population, GDP, geography, key government departments, and leadership[cite: 1].
* **Live News Integration:** Direct updates and headlines via Google News Canada[cite: 1].
* **Market Tracking:** TSX Composite index, USD/CAD exchange rates, and CPI inflation metrics[cite: 1].
* **Elections & Military:** Scheduled federal/provincial election calendars and Armed Forces updates[cite: 1].

---

## 🛠️ Tech Stack & Architecture

| Component | Technology / Method |
| :--- | :--- |
| **Frontend** | Single-file Vanilla HTML5 / CSS3 / ES6+ JavaScript[cite: 1] |
| **Styling** | Native CSS Variables with automatic `prefers-color-scheme` dark mode[cite: 1] |
| **Storage** | Browser `localStorage` API[cite: 1] |
| **Layout** | Responsive Mobile-First Container System[cite: 1] |

---

## 🚀 Quick Start & Local Setup

Simply clone the repository and open `index.html` in any web browser:

```bash
git clone [https://github.com/your-username/maple-toolkit.git](https://github.com/your-username/maple-toolkit.git)
cd maple-toolkit
open index.html
