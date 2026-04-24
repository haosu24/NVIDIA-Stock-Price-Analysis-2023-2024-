# NVIDIA-Stock-Price-Analysis-2023-2024-
NVIDIA Stock Price Analysis (2023-2024)
# NVIDIA Stock Price Analysis (2023-2024)

## Overview
A Python-based data analysis project examining NVIDIA (NVDA) stock price trends from January 2023 to December 2024. This project connects to the WRDS/CRSP database to retrieve real stock data, performs data cleaning and transformation, and generates visualizations to identify price patterns, moving averages, and volatility.

## Problem Statement
Analyze NVIDIA's stock performance during the AI boom period (2023-2024), identifying price trends, daily average prices, moving averages, and volatility patterns for beginner investors and finance students.

## Target User
- Beginner investors seeking data-driven insights
- Finance and economics students learning stock analysis with Python

## Data Source
| Item | Description |
|------|-------------|
| **Database** | WRDS (Wharton Research Data Services) / CRSP |
| **Ticker** | NVDA (NVIDIA Corporation) |
| **Period** | January 1, 2023 - December 31, 2024 |
| **Access Date** | April 22, 2026 |
| **Key Fields** | date, prc (price in cents), vol (volume), ret (return) |

## Methods
1. **Data Acquisition**: Connect to WRDS using Python `wrds` library
2. **Data Cleaning**: Convert price from cents to dollars, volume to millions, returns to percentages
3. **Feature Engineering**: Calculate daily average price
4. **Analysis**: Descriptive statistics, return distribution, moving averages (20-day, 50-day)
5. **Visualization**: Price trends, volume analysis, return histograms

## Key Findings
| Metric | Value |
|--------|-------|
| Total Return | -6.2% |
| Up Days | 282 / 502 (56%) |
| Daily Volatility | 3.18% |
| Highest Price | $12.24 |
| Lowest Price | $0.99 |

**Conclusion**: NVIDIA showed significant volatility with more up days than down days during the 2023-2024 period.

## Files in This Repository
| File | Description |
|------|-------------|
| `assignmentacc102.ipynb` | Main Jupyter notebook with full analysis workflow |
| `nvidia_data.xls` | Cleaned stock data output |
| `nvidia_analysis.png` | Summary charts (price trend, daily average, returns, volume) |
| `moving_averages.png` | Moving average trend chart (20-day and 50-day MA) |
| `README.md` | This file |

## How to Run

### Prerequisites
- Python 3.8 or higher
- WRDS account (for real data - optional, notebook includes demo data fallback)

### Steps

1. **Clone or download** this repository

2. **Install dependencies**:
```bash
pip install wrds pandas numpy matplotlib seaborn jupyter
