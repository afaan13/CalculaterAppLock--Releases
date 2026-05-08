# 🧮 Calculator Lock — Premium Privacy Suite

[![Android](https://img.shields.io/badge/Platform-Android-green.svg?style=for-the-badge&logo=android)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-purple.svg?style=for-the-badge&logo=kotlin)](https://kotlinlang.org)
[![Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-blue.svg?style=for-the-badge&logo=jetpackcompose)](https://developer.android.com/jetpack/compose)
[![Security](https://img.shields.io/badge/Security-AES%20256-red.svg?style=for-the-badge)](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)

Welcome to **Calculator Lock**, an ultra-secure, premium privacy guardian disguised as a fully functional mathematical calculator. Behind the elegant math interface lies a military-grade fortress designed to lock your applications, encrypt private files, capture snoopers, and keep your personal life entirely off the grid.

---

## 📸 Core App Interfaces

All the essential interfaces of the Calculator Lock application arranged in a clean, high-performance visual grid:

<table align="center" border="0" cellspacing="10" cellpadding="10">
  <tr>
    <td align="center" valign="top" width="33%">
      <img src="calculator_new.png" width="220" style="border-radius: 8px;" alt="Calculator Gate Screen"/><br/>
      <sub><b>1. Calculator Disguise</b></sub>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="dashboard.png" width="220" style="border-radius: 8px;" alt="Main Dashboard Screen"/><br/>
      <sub><b>2. Secure Vault</b></sub>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="apps_tab.png" width="220" style="border-radius: 8px;" alt="Apps Locker Tab Screen"/><br/>
      <sub><b>3. Smart App Locker</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="33%">
      <img src="calculator.png" width="220" style="border-radius: 8px;" alt="Classic Calculator"/><br/>
      <sub><b>4. Classic Theme</b></sub>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="intruder_gallery.png" width="220" style="border-radius: 8px;" alt="Intruder Selfie Gallery"/><br/>
      <sub><b>5. Intruder Selfie Gallery</b></sub>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="settings.png" width="220" style="border-radius: 8px;" alt="Advanced Settings Screen"/><br/>
      <sub><b>6. Advanced Settings</b></sub>
    </td>
  </tr>
</table>

---

## 🛡️ Ultimate Privacy & Feature Walkthrough

Here is the complete journey of our advanced security options, designed to protect you from physical and digital threats, ordered from first contact to the most advanced security layer:

### 1. The Gateway: Calculator Gate
* **What it is:** A fully functional, beautiful calculator for your everyday calculations.
* **How it works:** It behaves exactly like a standard calculator. Entering your secret PIN and pressing `=` triggers the biometric-grade transition to open your private vault.
* **Why it's clever:** Snoops will never suspect that a math utility hides a massive secure ecosystem.

### 2. The Command Center: Secure Vault Dashboard
* **What it is:** The control hub of your private world, split into intuitive, gorgeous tabs.
* **How it works:** Navigates effortlessly between the **Apps Lock** center, **Vault Features**, and **Advanced Settings**.
* **Why it's premium:** Uses a fluid modern design system with curated glassmorphism, smooth animations, and high-contrast dark modes.

### 3. The Safehouse: Encrypted Storage (Photos, Videos, Audios & Docs)
* **What it is:** A zero-knowledge, encrypted safehouse for your sensitive files (Photos, Videos, Audios, Notes, and Documents).
* **How it works:** Import items using our smart gallery picker (`GalleryPickerSheet.kt`). Files are AES-256 encrypted instantly and completely hidden from the Android system scanner.
* **Why it's secure:** Integrated secure media player (`VaultViewerScreen.kt`) streams your private videos directly from memory without decrypting them to the disk.

### 4. Smart App Locker (Guard Your Apps)
* **What it is:** A powerful application blocker that keeps unauthorized eyes out of your social media, banking, and private chats.
* **How it works:** Uses a high-performance accessibility layer (`AppLockAccessibilityService.kt`) to block protected apps instantly when opened.
* **Why it's smart:** Smart session tracking (`SessionLockManager.kt`) ensures that you don't get constantly re-locked while switching between tasks or using the keyboard.

### 5. The Active Sentry: Intruder Selfie & Alarm
* **What it is:** A fully automated front-camera mugshot capture system.
* **How it works:** Whenever someone enters a wrong PIN, the app silently captures a high-resolution photo of them, logging the exact time and playing a discreet alarm tone to notify you of unauthorized attempts.

### 6. The Illusionist: Fake Crash Overlay
* **What it is:** An overlay that tricks persistent snoopers by throwing a realistic "This application has stopped working" crash dialog when they try to open locked apps. They will click "OK" and walk away, thinking it's a system glitch.

### 7. The Ghost: Stealth Mode & Icon Disguise
* **What it is:** Change the app's launcher icon to look like a weather app, compass, or a simple notepad, blending perfectly into your app drawer to maintain absolute secrecy.

### 8. Biometric Access & Fast-Pass
* **What it is:** Gain lightning-fast access to your vault using your fingerprint or facial recognition, backed up by encrypted security questions for easy password recovery.

### 9. Cloud Recovery & Secure Backup (Google Drive)
* **What it is:** Provides local backup as well as a secure, encrypted Google Drive sync powered by automated OAuth2 authentication. Your files are safe even if you lose or damage your phone.

### 10. The Recycle Bin (Second Chance)
* **What it is:** A secure temporary bin to recover accidentally deleted files from the vault before permanent purging.

### 11. Panic Mode (Shake to Lock)
* **What it is:** If someone approaches you unexpectedly while your vault is open, simply shake your phone. The app instantly destroys the decrypted memory space and returns to the harmless calculator screen.

### 12. Anti-Uninstall Shield
* **What it is:** Protects the application from being uninstalled by intruders or thieves trying to bypass the locks by securing the app under device administrative safety rules.

### 13. Style Customizer & Lock Themes
* **What it is:** Customize your lock screen with rich premium themes, dynamic gradient backgrounds, and fully personalized pattern styles (custom line colors, path widths, and touch feedback).

---

## 🛠️ Technical Architecture

* **UI Framework:** 100% Jetpack Compose with Material Design 3.
* **Database:** Room DB with safe, asynchronous migrations for metadata tracking.
* **Security:** AES-256 local encryption on files, secure window flags (`FLAG_SECURE` to block screenshots and recent-apps preview), and Encrypted SharedPreferences for credentials.
* **Background Services:** Accessibility Service with custom intent/overlay filtering to prevent system bypasses.

---

## 🚀 How to Build the Production (PRD) APK

To compile and package the optimized release-grade production version of the application:

1. Clone this repository to your system.
2. Open a terminal in the root directory.
3. Run the optimized release build command:
   ```bash
   ./gradlew assembleRelease
   ```
4. Find the production APK at:
   `app/build/outputs/apk/release/app-release-unsigned.apk` (or signed, if Keystore properties are active).

---
<p align="center">Developed with ❤️ by Afaan.</p>
