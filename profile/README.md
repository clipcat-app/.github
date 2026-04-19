# Clipcat

Clipcat lets you take a photo on Android and instantly send it to your Windows PC over your local network.

This workspace contains two apps:
- Android app: capture + send
- Windows app: receive + copy/save/preview

## For Users

### What it does
- Pairs Android and Windows by scanning a QR code once.
- Sends images directly on local network.
- Supports copy to clipboard, save to folder, and preview on Windows.

### Basic usage
1. Install and start the Windows app.
2. From the tray menu, open **Show Pairing QR**.
3. On Android, open Clipcat and scan the QR.
4. Capture and send.

### Privacy and Security
- Transfer is local-network only.
- Payloads are encrypted with AES-GCM.
- Android pairing data is stored in encrypted app storage.
- Windows pairing identity is stored in user-scoped protected storage.

### Platform Notes
- Windows settings include a configurable listening port.
- Android app supports full quality and fast transfer mode.

### GitHub repos
- Android: https://github.com/clipcat-app/clipcat-android
- Windows: https://github.com/clipcat-app/clipcat-windows

## For Developers

### Build
These are published as separate repositories. Clone the one you want to work on and build from that repo root.

Windows (from https://github.com/clipcat-app/clipcat-windows):
```powershell
dotnet build Clipcat.csproj
```

Android (from https://github.com/clipcat-app/clipcat-android):
```powershell
./gradlew.bat assembleDebug
```
