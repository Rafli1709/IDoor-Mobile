# 📱 iDoor (Android app)

The Android app for **iDoor**, a smart door lock that opens with your phone over **NFC**. You tap your phone on the door's NFC tag, the app sends what it read to the [IDoor API](https://github.com/Rafli1709/IDoor-API), and the API decides whether you may open that door. The app also lets admins manage users and door devices, and lets owners share their doors with other people.

This app needs the **IDoor API** running somewhere it can reach. Set that up first.

---

## ✨ What it does

**For every user**

- First-run onboarding screens, then **register** or **log in**. The login is remembered on the phone.
- **Tap to unlock:** while the app is open, it listens for NFC tags. When you tap the door's tag, it reads the device IMEI, the encrypted password and the door status, sends them to the API with your user ID and your phone's ID and model, and writes the answer (**Berhasil** or **Gagal**) back to the tag. The phone vibrates when a tag is found.

**Admin screens**

- Dashboard with totals.
- **Manage users:** add, edit and delete users.
- **Manage tools:** add, edit and delete door devices (name, owner, IMEI and secret key).

**User screens**

- Dashboard with the doors you own and the doors shared with you.
- **My tools:** add, edit and delete your own devices.
- **Manage access:** share one of your doors with another user, see who has access, and remove access.
- **History:** every unlock attempt on your doors, or made by you.
- **Profile:** view and edit your name, username, email, phone number, gender, date of birth and address.

## 🧰 Tech stack

- Kotlin 1.9, Jetpack Compose with Material 3, Navigation Compose
- Hilt for dependency injection
- Retrofit 2 and OkHttp 4 for the API, with the login token added to every request
- DataStore for saving the login and device info
- Android NFC reader mode (NFC-A and NFC-B, NDEF messages)
- `minSdk` 30 (Android 11), `targetSdk` 34, Android Gradle Plugin 8.2, Gradle 8.2

## 📁 Where things are

```
app/src/main/java/com/example/idoor/
├── MainActivity.kt          Starts the app and NFC reader mode
├── nfc/NfcHelper.kt         Reads the door tag, calls the API, writes the result back
├── util/Constants.kt        BASE_URL: the address of the IDoor API
├── di/MainModule.kt         Retrofit, OkHttp and repositories
├── data/                    Request and response models, Retrofit interfaces
├── repository/              Talks to the API and to DataStore
├── navigation/              Screens and routes
└── screen/                  Login, register, admin and user screens
```

---

## 🚀 Run it on your own phone

### 1. What you need

- **Android Studio** (Hedgehog 2023.1 or newer). It comes with the JDK and the Android SDK that this project needs.
- An **Android phone with NFC**, running Android 11 or newer. The app requires NFC, so it will not install on an emulator or on phones without NFC.
- A USB cable, and **USB debugging** turned on in the phone's Developer options.
- The **IDoor API** running and reachable from the phone (see its README).
- An NFC tag on the door device that holds the data described in "How the tag is read" below.

### 2. Get the code

Pick one:

- **Clone:** `git clone https://github.com/Rafli1709/IDoor-Mobile.git`
- **Fork:** press **Fork** on GitHub, then clone your own copy, using your username.
- **Download:** on GitHub press **Code → Download ZIP** and unzip it.

Then in Android Studio choose **File → Open** and pick the project folder. Wait until the Gradle sync at the bottom finishes. The first sync downloads everything it needs and can take several minutes.

### 3. Point the app to your API

Open `app/src/main/java/com/example/idoor/util/Constants.kt` and set `BASE_URL` to your API address. It must end with `/api/`:

```kotlin
const val BASE_URL = "https://your-api-address/api/"
```

The value in the repo is an old temporary address and will not work, so you have to change it.

**Use an `https://` address.** Android blocks plain `http://` by default. Two easy ways:

- **Tunnel (recommended):** run the API on your computer with `php artisan serve`, then open a tunnel to it with a tool such as [ngrok](https://ngrok.com) (`ngrok http 8000`). Put the `https://...` address it gives you, plus `/api/`, in `BASE_URL`.
- **Plain HTTP on your Wi-Fi (for testing only):** run the API with `php artisan serve --host=0.0.0.0 --port=8000`, set `BASE_URL` to `http://<your-computer-ip>:8000/api/`, and add `android:usesCleartextTraffic="true"` to the `<application>` tag in `app/src/main/AndroidManifest.xml`.

### 4. Run the app

1. Plug in your phone and accept the USB debugging prompt on it.
2. Pick your phone in the device list at the top of Android Studio.
3. Press **Run ▶**.

To build an APK file instead, choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**. The file is saved in `app/build/outputs/apk/debug/`.

### 5. Log in

Register a new account in the app (it gets the `user` role), or log in with one of the sample accounts created by the API's `DataSeeder`. Make sure NFC is turned on in the phone's settings.

---

## 🏷️ How the tag is read

The app expects an NDEF message with at least three text records, in this order:

1. The door device's IMEI
2. The device password (the secret key encrypted with Blowfish, as stored by the API)
3. The door status

After the API answers, the app writes one text record with the result back to the tag, if the tag is writable.

## 🛠️ Common problems

- **The app cannot log in or shows a connection error:** check `BASE_URL`, make sure it ends with `/api/`, and open that address in the phone's browser to see if it loads.
- **It works over ngrok one day and not the next:** free ngrok addresses change each time you start ngrok. Update `BASE_URL` and run the app again.
- **Nothing happens when tapping a tag:** keep the app open on screen, turn NFC on, and check that the tag holds the three records above.
- **The app will not install:** the phone must run Android 11 or newer and have NFC.
