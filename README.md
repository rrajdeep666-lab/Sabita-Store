# Sabita Store – Android app starter project

This is an Android Studio project for an offline-first kirana shop app.

## Included
- Product/stock entry with category, purchase price, selling price and opening quantity
- Billing: add products to a bill, adjust quantity, complete sale
- Stock automatically decreases after a completed sale
- Dashboard with today's sales and estimated gross profit
- Reports with today's and all-time totals
- Local SQLite database on the phone

## Build an installable APK
1. Install Android Studio on a computer.
2. Open this `SabitaStore` folder in Android Studio.
3. Allow Gradle sync and install the Android SDK Platform 35 if prompted.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio will show the generated APK location. Copy it to your Android phone and install it.

## Important notes
- This is source code, not a precompiled APK.
- Data is stored locally on the phone. Uninstalling the app or clearing its data can erase records. Add a backup/export feature before relying on it for business records.
- Profit shown is estimated gross profit, not net profit. It excludes expenses, taxes, discounts and returns.
- Test with sample products and bills before using it for real transactions.
