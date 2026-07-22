# SmartCity Bridge Guide

The "Connection Error: Failed to fetch" happens when the Python backend (the bridge) is not running. 

## 🚀 How to fix it permanently
I have created a shortcut script for you:
1.  Go to the folder: `c:\main project\smartcity`
2.  Find the file: **`start_bridge.bat`**
3.  **Double-click it** to start the bridge.

> [!IMPORTANT]
> Keep the black command window open while you are using the app. If you close it, the app won't be able to talk to the MySQL database.

If you ever see the red "Connection Error" again, just run this script!

## 📱 Running on Android Phone
I have enabled **Location**, **Internet**, and **Camera** permissions for your Android app.

To connect your physical phone to the database:
1.  **Find your PC's IP**: Open a terminal and type `ipconfig`. Look for "IPv4 Address" (e.g., `192.168.1.5`).
2.  **Update the App**: In `lib/database_helper.dart`, change `localhost` to your PC's IP:
    - From: `final String _baseUrl = 'http://localhost:8000';`
    - To: `final String _baseUrl = 'http://192.168.1.5:8000';`
3.  **Network**: Ensure both your phone and PC are on the **same Wi-Fi network**.

> [!TIP]
> I've already enabled "Cleartext Traffic" in the Android Manifest, so you don't need to worry about HTTPS during development.
