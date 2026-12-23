# VendBridge App - Product Analytics | NexaLink

[VendBridge Dashboard](vendbridge-dashboard.png)

## Business Problem
NexaLink launched VendBridge, a new digital marketplace app, 3 months ago after heavy marketing spend. The product team wants to know: Is the app actually being adopted? Are users staying and transacting, or installing then leaving?

## Dataset
VendBridge App Daily Performance | 1 Jun - 31 Aug 2023
920 Rows | 5 Regions (US, Canada, EMEA, LATAM, APAC) | 2 Devices (Android, iOS)
Columns: Date, Region, Device, Total App Installs, User Sign-Ups, Daily Active Users, Num_Transactions, Uninstalls, Number of App Crashes, Avg Time Spent per User (min)

## Tools Used
Power BI | Power Query | DAX

## Data Cleaning (Power Query)
- Removed blank columns and fixed data types (Installs, Sign-Ups, DAU to Whole Numbers)
- Rounded decimal values from source file
- Created Month column and DAX measures: Install-to-Signup Conversion %, Uninstall Rate, Crashes per 1,000 DAU, Transactions per DAU
- Added Date table for time-trend analysis

## Dashboard
1. **Adoption Funnel** - Installs → Sign-Ups → DAU → Transactions
2. **Trend by Month** - Installs grew Jun (1.67M) → Jul (1.82M) → Aug (1.98M)
3. **By Region & Device** - US leads, Android leads installs, iOS leads crashes
4. **App Health** - Uninstalls, Crashes, Avg Time Spent per User

## Key Insights
1. **Strong growth: 5.47M installs, 3.44M sign-ups in 3 months.** Installs grew every month.
2. **Conversion is good: 62.9% of installers sign up.** Funnel is working.
3. **Engagement gap: Only 1.39M transactions from 2.66M DAU** - users are opening app but not all transacting.
4. **US drives the business: 28.7% of all installs (1.57M) and 30.1% of transactions.**
5. **iOS stability problem: iOS = 42% of installs but 60% of all crashes (69,290 vs 46,458 on Android).** Urgent fix needed.
6. **Churn is low: 0.72% uninstall rate (39,169 uninstalls).** Retention is healthy.

## Recommendations
1. **Fix iOS crashes first** - iOS users crash 2.3x more per install. This is blocking transactions.
2. **Convert DAU to buyers** - Add in-app nudges / offers for active users who haven't transacted.
3. **Double down on US + Android** - Highest installs and transactions, scale marketing there.
4. **Investigate LATAM** - Lowest installs (593k) and transactions, check localisation / payment issues.
