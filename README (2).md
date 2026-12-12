<div align="center">

# 🏦 Bank Transaction & Fraud Analysis

### Exploratory data analysis and rule-based fraud-signal detection on 2,512 bank transactions

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C8CBF?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**2,512** transactions · **495** accounts · **16** features · **12** high-priority fraud cases

</div>

---

## 📌 Overview

This project explores a bank transactions dataset to understand customer behaviour and to surface **suspicious activity** without using a labelled fraud column. Instead of training a model, it combines several behavioural red flags into a simple **risk score** that narrows thousands of records down to a short list of cases worth investigating.

**Questions the notebook answers**

- How are transaction amounts distributed, and where do the high outliers sit?
- Which channels, occupations, cities and days see the most activity?
- How common are repeated failed logins?
- Are devices and IP addresses shared across accounts?
- Are there "impossible travel" jumps between cities?
- Which transactions trigger **two or more** fraud signals at once?

---

## 🗂️ Dataset

File: `bank_transactions_data_2.csv` · **2,512 rows × 16 columns** · no missing values · no duplicates

| Column | Description |
|---|---|
| `TransactionID`, `AccountID` | Identifiers |
| `TransactionAmount` | Value of the transaction ($) |
| `TransactionDate`, `PreviousTransactionDate` | Timestamps (converted to `datetime`) |
| `TransactionType` | Debit or Credit |
| `Location` | City of the transaction |
| `DeviceID`, `IP Address`, `MerchantID` | Device, network and merchant identifiers |
| `Channel` | ATM, Online or Branch |
| `CustomerAge`, `CustomerOccupation` | Customer profile |
| `TransactionDuration` | Time taken, in seconds |
| `LoginAttempts` | Number of login attempts for the transaction |
| `AccountBalance` | Balance after the transaction |

---

## 🔬 Workflow

```
 Load data ──► Clean & type-cast ──► Univariate EDA ──► Behavioural analysis ──► Risk scoring ──► Conclusions
```

1. **Data preparation:** cast IDs to strings, parse dates, split numerical and categorical columns, check duplicates and nulls.
2. **Exploratory analysis:** distributions, channel/type/occupation breakdowns, city activity, age profile, seasonality.
3. **Fraud-signal analysis:** login attempts, shared devices/IPs, rapid location jumps, abnormal durations.
4. **Risk scoring:** combine four binary flags into a score from 0 to 4 per transaction.

---

## 📊 Key Findings

### Customer & Transaction Profile

| Metric | Result |
|---|---|
| Median / mean amount | **$211.14** / **$297.59** (strongly right-skewed) |
| Outlier cutoff (IQR rule) | **≈ $913.49**, maximum **$1,919.11** |
| Debit vs Credit | **77.39%** (1,944) vs **22.61%** (568) |
| Channels | Branch 34.6% · ATM 33.2% · Online 32.3% |
| Top occupation by volume | Students (26.2%), but all four groups are close to 25% |
| Customer age | 18 to 80, mean **44.7** |
| Typical duration | median **112.5 s**, range 10 to 300 s |
| Busiest day | **Monday** (1,070+ transactions); **no weekend activity at all** |

### 🚩 Fraud Signals

| Signal | What was found |
|---|---|
| **Multiple login attempts** | 95.14% succeed on the first try; **95 transactions (3.78%)** needed 3 to 5 attempts |
| **Large amount + failed logins** | Only **3 transactions** overlap both: `TX000275`, `TX000899`, `TX001214` |
| **Impossible travel** | **49** consecutive transactions in different cities within 24 hours, many under 2 hours (e.g. `AC00151` Omaha → Chicago in ~26 seconds) |
| **Shared devices / IPs** | 89.4% of devices and 93.2% of IPs are shared across accounts, so sharing alone is **not** a useful signal |
| **Extreme durations** | 88 transactions under 20 s and 2 at 300 s; weak on their own, useful as a supporting signal |

### 🎯 Risk Score

Each transaction earns **+1** for every flag it triggers:

| # | Red flag |
|---|---|
| 1 | 3 or more login attempts |
| 2 | Amount above the outlier cutoff (~$913.49) |
| 3 | City change within 24 hours of the previous transaction on the same account |
| 4 | Duration under 20 s or exactly 300 s |

**Result:** only **12 of 2,512 transactions (0.48%)** trigger two or more flags, each on a different account.

| Priority case | Why it stands out |
|---|---|
| `TX002263` (AC00279, Oklahoma City) | Highest risk with **3 flags** at once |
| `TX000899` | **$1,531.31** with 4 login attempts |
| `TX000191` | **$1,422.55** with a rapid city jump |

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone <https://github.com/Prathamesh0627/Bank-Transaction-Fraud-Analysis.git>
cd <Bank-Transaction-Fraud-Analysis>

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Add the dataset
#    Place bank_transactions_data_2.csv in the project folder and update the
#    path in the first cell (the notebook originally reads /content/..., a Google Colab path).

# 4. Launch the notebook
jupyter notebook Bank_Transaction___Fraud_Analysis.ipynb
```

> 💡 You can also upload the notebook and CSV to **Google Colab** and run it with no local setup.

---

## 📁 Project Structure

```
├── Bank_Transaction___Fraud_Analysis.ipynb   # Full analysis
├── bank_transactions_data_2.csv              # Dataset
└── README.md
```

---

## 🛠️ Tech Stack

| Purpose | Tools |
|---|---|
| Data handling | `pandas`, `numpy` |
| Visualisation | `matplotlib`, `seaborn` |
| Environment | Jupyter Notebook / Google Colab |

---

## 🔭 Future Improvements

- Weight the risk flags instead of counting them equally
- Add an unsupervised model such as **Isolation Forest** to compare against the rule-based score
- Use per-account baselines (for example, amount versus that account's own average)
- Calculate real travel feasibility between cities rather than a fixed 2-hour cutoff
- Build an interactive dashboard for fraud analysts

---

## ⚠️ Limitations

- The dataset has **no ground-truth fraud labels**, so flags indicate *suspicion*, not confirmed fraud.
- Thresholds (IQR cutoff, 3+ logins, 24-hour window, duration limits) are heuristic choices.

---

<div align="center">

⭐ If you found this project useful, consider giving it a star!

</div>
