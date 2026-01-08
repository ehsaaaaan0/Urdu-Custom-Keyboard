# Urdu Custom Keyboard for Android 🇵🇰

**Urdu Custom Keyboard** is a specialized Android Input Method Editor (IME) designed to provide a seamless and native Urdu typing experience. Built with performance and usability in mind, this keyboard allows users to type Urdu script with ease, featuring the beautiful **Noto Nastaliq Urdu** font and a custom-tailored layout.

Whether you're looking for an **Urdu typing app**, a **custom Android keyboard**, or interested in **Android IME development**, this project serves as a robust foundation.

## 🚀 Features

- **Native Urdu Layout**: Optimized for the Urdu alphabet and common ligatures.
- **Noto Nastaliq Urdu Support**: Integrated high-quality font for superior readability.
- **Numeric & Symbol Modes**: Easy switching between alphabets, numbers, and special characters.
- **Modern Android Support**: Fully compatible with Android 14 (API 34) and migrated to **AndroidX**.
- **Lightweight & Fast**: Minimal memory footprint using the `InputMethodService` API.
- **Custom Themes**: Flexible XML-based design for UI customization.

---

## 📸 Screenshots

| Splash/Main | Keyboard Layout | In-App Usage |
| :---: | :---: | :---: |
| ![Main Screen](Screenshot_20190829-160019_Messages.jpg) | ![Keyboard](Screenshot_20190829-160028_Messages.jpg) | ![Messages](Screenshot_20190829-160121_Messages.jpg) |

---

## 🛠 How to Enable the Urdu Keyboard

Follow these steps to set up the keyboard on your Android device:

1.  **Open Settings**: Navigate to your phone's main settings menu.
2.  **Go to Languages & Input**: Search for "Languages & input" or "Keyboard" settings.
3.  **Manage Keyboards**: Tap on "On-screen keyboard" or "Manage keyboards".
4.  **Enable Urdu Keyboard**: Toggle the switch for **Urdu Keyboard** to "On".
5.  **Switch Keyboard**: Open any app (like Messages), pull down the notification shade or tap the keyboard icon at the bottom right, and select **Urdu Keyboard**.

---

## 💻 Technical Implementation

### 1. Service Declaration
The keyboard runs as a background service using the `BIND_INPUT_METHOD` permission.

```xml
<service
    android:name=".MyKeyboard"
    android:permission="android.permission.BIND_INPUT_METHOD"
    android:exported="true">
    <meta-data
        android:name="android.view.im"
        android:resource="@xml/method"/>
    <intent-filter>
        <action android:name="android.view.InputMethod"/>
    </intent-filter>
</service>
```

### 2. Handling Key Presses
The core logic resides in extending `InputMethodService`. We use `InputConnection` to commit text to the active editor.

```java
@Override
public void onKey(int primaryCode, int[] keyCodes) {
    InputConnection ic = getCurrentInputConnection();
    switch (primaryCode) {
        case Keyboard.KEYCODE_DELETE:
            ic.deleteSurroundingText(1, 0);
            break;
        default:
            char code = (char) primaryCode;
            ic.commitText(String.valueOf(code), 1);
    }
}
```

### 3. Custom Font Rendering
To ensure Urdu looks perfect, we override the default system fonts within the keyboard context.

```java
FontsOverride.setDefaultFont(this, "DEFAULT", "fonts/NotoNastaliqUrdu-Regular.ttf");
```

---

## 🏗 Build Requirements

- **Android Studio** Hedgehog or newer.
- **Gradle**: 8.5
- **Android SDK**: API 34 (Compile & Target)
- **Language**: Java & XML

## 🔑 Keywords
`Android Urdu Keyboard`, `Urdu IME`, `Custom Android Keyboard`, `Urdu Typing`, `AndroidX`, `InputMethodService`, `Nastaliq Keyboard`, `Pakistan Keyboard App`.

---

