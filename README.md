# Lumpsum Mutual Fund Return Calculator Engine 📊

An interactive, responsive client-side financial planning module engineered to calculate the long-term future value of one-time lumpsum mutual fund investments in Indian Rupees (INR). 

Live Production Application: [WealthCalculatory](https://wealthcalculatory.com/)

## 🧮 Mathematical Formulas Implemented

### 1. Future Value Corpus
The core calculation engine executes a standard annualized compound interest matrix:
$$A = P \times (1 + r)^n$$

Where:
* **A**: Ultimate future valuation corpus
* **P**: Initial lumpsum principal capital input
* **r**: Expected annual return percentage (converted to decimal format)
* **n**: Total investment tenure matching structural layout durations

### 2. Real Purchasing Power (Inflation Correction Matrix)
To neutralize future currency devaluation, an optional step applies a deflation divisor to the final calculation:
$$\text{Real Value} = \frac{A}{(1 + \text{inflation rate})^n}$$

---

## ⚙️ Key Component Integrations
* **UI/UX Core:** Tailwind CSS via standard script runtime parameters.
* **Data Visualization Engine:** Chart.js handling dynamic doughnut allocations between baseline asset capitals and wealth generation yields.
* **Document Compilation Engine:** html2canvas combined with jsPDF for seamless local client-side PDF report compilation downloads.

---

## 🌐 Live Implementation & Practical Utilities
This algorithmic engine is live and actively hosted across various modular financial tools. To test or compare variables against live market conditions, access the production deployment over at [WealthCalculatory Lumpsum Mutual Fund Calculator](https://wealthcalculatory.com/).
