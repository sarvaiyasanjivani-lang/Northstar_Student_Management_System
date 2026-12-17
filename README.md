# Northstar School – Student Management System(Website)

A starter full-stack school management application using Python Flask, SQLite, HTML, CSS and JavaScript, with an Android Kotlin WebView wrapper.

## 1. Run the web application on Windows

1. Install Python 3.10 or newer.
2. Extract this ZIP.
3. Open the `Northstar_Student_Management_System` folder in VS Code.
4. Open Terminal in that folder and run:

```bash
python -m venv venv
venv\\Scripts\\activate
pip install -r requirements.txt
python app.py
```

5. Open `http://127.0.0.1:5000` in Chrome.

**Demo login**
- Email: `sarvaiyasanjivani@gmail.com`
- Password: `s@njiv@ni20@`

Change the demo password and `SECRET_KEY` before real deployment.

## 2. Open it on an Android phone

The included Android project is a WebView client. The phone and computer must be on the same Wi-Fi network. Find your computer's local IPv4 address using `ipconfig`, then edit `BASE_URL` in `MainActivity.kt`, for example `http://192.168.1.10:5000/`. Start Flask with `python app.py`, then run the Android project from Android Studio on your phone with USB debugging enabled.

For a production app, deploy Flask with HTTPS and set `BASE_URL` to the HTTPS domain. Do not publish the development server or use the demo credentials.

## 3. Android Studio build

Open the `android` folder in Android Studio, allow Gradle sync, set the server URL, connect an Android phone with Developer options > USB debugging enabled, then press Run. To create an installable APK use **Build > Build Bundle(s) / APK(s) > Build APK(s)**. Copy the generated APK to the phone and install it (allow installation from that source if Android asks).

## Included modules

Authentication & Login, Dashboard, Users, Fees, Homework, Examination, Reports, Settings. Includes SQLite-backed user/fees/homework/exam records, old-paper upload, CSV exports and database backup.

## Important implementation notes

- This is a working starter project, not a certified production school ERP.
- Forgot/reset password is a local demo flow; a real deployment must use expiring, single-use email reset tokens.
- Excel/PDF export, role-level authorization, student/teacher master records, fee receipt PDF generation, notification delivery, and cloud backups need production configuration and extension.
- Upload validation, HTTPS, secure secrets, database backups, audit logging, and tested restore procedures are required before handling real student data.
