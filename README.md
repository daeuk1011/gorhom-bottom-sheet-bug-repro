# gorhom-bottom-sheet-minimal-repro

This repository is a minimal reproduction for a bug found in `@gorhom/react-native-bottom-sheet`.

---

## 🐞 Issue Description

- When using **two bottom sheets with refs**,
  after opening & closing the left sheet and then opening & closing the right sheet,
  the **left sheet automatically reopens without any button press**.

---

## 📱 Environment

- `@gorhom/bottom-sheet`: 5.2.3
- `react-native`: 0.79.5
- `react-native-reanimated`: 3.17.4
- `react-native-gesture-handler`: 2.24.0
- Platform: iOS
- Device: **Real device (development build)**  
  ⚠️ Not reproducible on iOS Simulator

---

## 🔄 Steps to Reproduce

1. Tap the **left button** → left bottom sheet opens.
2. Close the left bottom sheet.
3. Tap the **right button** → right bottom sheet opens.
4. Close the right bottom sheet.
5. **Unexpected behavior:** the left bottom sheet reopens automatically.

---

## ✅ Expected Behavior

- After closing the right bottom sheet, **no other sheet should reopen automatically**.

---

## 🚨 Actual Behavior

- After closing the right bottom sheet,  
  the **left bottom sheet unexpectedly reopens** even though no button was pressed.
- This only occurs on **iOS real device (development build)**.

---

## ▶️ Demo

Run the following commands:

```bash
npm install
npm run ios   # install on a real iOS device
```
