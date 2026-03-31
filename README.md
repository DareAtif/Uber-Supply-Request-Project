# Uber Supply-Demand Gap Analysis

## 📊 Project Overview
This project analyzes Uber trip request data to identify root causes of trip cancellations and car unavailability. The goal is to provide data-driven recommendations to improve operational efficiency and reduce revenue loss.

## 🎯 Business Problem
Uber faces two major operational challenges:
- **Driver Cancellations**: Drivers cancel ride requests
- **No Cars Available**: Insufficient vehicles to meet demand

These issues lead to:
- Customer dissatisfaction
- Lost revenue opportunities
- Poor service reliability

## 📈 Key Findings

### Peak Problem Periods
| Time Slot | Pickup Point | Main Issue | Count |
|-----------|--------------|------------|-------|
| Morning (5-8 AM) | City | Cancellations | 1,066 |
| Evening (5-9 PM) | Airport | No Cars Available | 1,713 |

### Overall Statistics
- Total Requests: 6,745
- Completed Trips: 2,831 (42%)
- Cancelled Trips: 1,264 (18.7%)
- No Cars Available: 2,650 (39.3%)

## 💡 Recommendations

1. **Airport Operations**
   - Establish permanent cab stands at airport
   - Implement surge pricing during evening hours
   - Create dedicated airport fleet

2. **City Morning Trips**
   - Offer driver incentives for airport-bound morning trips
   - Consider minimum fare guarantees for long-distance trips

3. **Fleet Management**
   - Increase overall fleet size
   - Implement predictive demand forecasting
   - Balance cab distribution between city and airport

## 🛠️ Technologies Used
- Python 3.9+
- Pandas for data manipulation
- Matplotlib & Seaborn for visualization
- Jupyter Notebook

## 📊 Visualizations
The analysis includes:
- Status distribution plots
- Time-based demand analysis
- Pickup point comparisons
- Gap analysis across time slots

## 🚀 How to Run

### Prerequisites
```bash
pip install -r requirements.txt