# 📊 Excel for Finance & Accounting

Master **Microsoft Excel** for Finance — formulas, shortcuts, templates, and financial modeling techniques every commerce professional needs.

---

## 🎯 What's Inside

- [Essential Formulas](#-essential-formulas)
- [Financial Functions](#-financial-functions)
- [Keyboard Shortcuts](#-keyboard-shortcuts)
- [Pivot Table Guide](#-pivot-tables)
- [Financial Modeling Tips](#-financial-modeling)
- [Templates](#-templates)

---

## 📐 Essential Formulas

### Lookup & Reference

| Formula | Use Case | Example |
|---------|----------|---------|
| `VLOOKUP` | Find data in a table | `=VLOOKUP(A2, Sheet2!A:D, 4, FALSE)` |
| `HLOOKUP` | Horizontal lookup | `=HLOOKUP("Sales", A1:Z2, 2, FALSE)` |
| `INDEX-MATCH` | Flexible lookup (better than VLOOKUP) | `=INDEX(C:C, MATCH(A2, A:A, 0))` |
| `XLOOKUP` | Modern replacement for VLOOKUP | `=XLOOKUP(A2, B:B, C:C)` |

### Conditional & Logical

| Formula | Use Case | Example |
|---------|----------|---------|
| `IF` | Decision making | `=IF(A2>10000, "High", "Low")` |
| `SUMIF` | Conditional sum | `=SUMIF(B:B, "Sales", C:C)` |
| `COUNTIF` | Conditional count | `=COUNTIF(A:A, ">1000")` |
| `IFERROR` | Error handling | `=IFERROR(A2/B2, 0)` |

### Text & Date

| Formula | Use Case |
|---------|----------|
| `CONCATENATE / &` | Join text |
| `LEFT / RIGHT / MID` | Extract text portions |
| `TEXT` | Format numbers as text |
| `EOMONTH` | End of month date |
| `NETWORKDAYS` | Working days between dates |

---

## 💰 Financial Functions

| Function | Purpose | Syntax |
|----------|---------|--------|
| **PMT** | Loan EMI calculation | `=PMT(rate, nper, pv)` |
| **FV** | Future value of investment | `=FV(rate, nper, pmt, pv)` |
| **PV** | Present value | `=PV(rate, nper, pmt, fv)` |
| **NPV** | Net Present Value | `=NPV(rate, cashflows)` |
| **IRR** | Internal Rate of Return | `=IRR(cashflows)` |
| **XIRR** | IRR with dates | `=XIRR(values, dates)` |
| **RATE** | Interest rate | `=RATE(nper, pmt, pv, fv)` |
| **NPER** | Number of periods | `=NPER(rate, pmt, pv, fv)` |
| **SLN** | Straight-line depreciation | `=SLN(cost, salvage, life)` |
| **DB** | Declining balance depreciation | `=DB(cost, salvage, life, period)` |

### EMI Calculator Example

```
Loan Amount: Rs.10,00,000
Interest: 8.5% per annum
Tenure: 20 years

=PMT(8.5%/12, 20*12, -1000000)
Result: Rs.8,678 per month
```

---

## ⌨️ Keyboard Shortcuts

### Navigation
| Shortcut | Action |
|----------|--------|
| `Ctrl + Home` | Go to cell A1 |
| `Ctrl + End` | Go to last used cell |
| `Ctrl + Arrow` | Jump to edge of data |
| `Ctrl + G` | Go To dialog |

### Formatting
| Shortcut | Action |
|----------|--------|
| `Ctrl + 1` | Format Cells dialog |
| `Ctrl + B/I/U` | Bold / Italic / Underline |
| `Ctrl + Shift + $` | Currency format |
| `Ctrl + Shift + %` | Percentage format |
| `Alt + Enter` | New line in cell |

### Productivity
| Shortcut | Action |
|----------|--------|
| `Ctrl + ;` | Insert today's date |
| `Ctrl + D` | Fill down |
| `Ctrl + Shift + L` | Toggle filters |
| `Alt + =` | Auto SUM |
| `F4` | Repeat last action / Toggle absolute reference |
| `Ctrl + T` | Create table |

---

## 📊 Pivot Tables

### When to Use
- Summarizing large datasets
- Creating reports from raw data
- Comparing categories (departments, months, products)
- Finding patterns in financial data

### Quick Steps
1. Select your data (Ctrl+A)
2. Insert → Pivot Table
3. Drag fields: Rows, Columns, Values
4. Use Filters for specific views
5. Right-click → Value Field Settings for Sum/Count/Average

### Pro Tips
- Always format source data as a **Table** (Ctrl+T)
- Use **Slicers** for visual filtering
- **Calculated fields** for custom ratios
- **Refresh** (Alt+F5) when source data changes

---

## 📈 Financial Modeling

### Best Practices
1. **Color coding**: Blue = inputs, Black = formulas, Green = links
2. **One formula per row** — don't mix logic
3. **No hardcoded numbers** in formulas
4. **Separate tabs**: Assumptions | Income Statement | Balance Sheet | Cash Flow
5. **Circular references** — avoid them (use iterative calculation only if needed)

### Model Structure
```
Tab 1: Assumptions & Inputs
Tab 2: Revenue Model
Tab 3: Income Statement
Tab 4: Balance Sheet
Tab 5: Cash Flow Statement
Tab 6: Ratios & Dashboard
Tab 7: Valuation (DCF)
```

---

## 📁 Templates

| Template | Description |
|----------|-------------|
| Budget Tracker | Monthly income & expense tracking |
| Invoice Generator | GST-compliant invoice format |
| Loan EMI Calculator | With amortization schedule |
| Financial Dashboard | Key ratios with charts |
| Cash Flow Statement | Indirect method format |

---

## 📚 Who is this for?

- 🎓 B.Com / MBA students learning Excel
- 💼 Accountants & finance professionals
- 📊 Financial analysts building models
- 🏦 Banking & CA exam aspirants
- 🏢 Small business owners

---

Made with 📊 by [Nakshatra Prakash](https://github.com/nakshatra-blr)

⭐ **Star this repo — bookmark it for daily use!**