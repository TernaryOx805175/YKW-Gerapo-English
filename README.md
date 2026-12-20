
# YKW-Gerapo-English

Yo-kai Watch: Gerapo Rhythm - unofficial English fan translation
Not affiliated with or endorsed by LEVEL-5. Free. For game version 1.0.12.

<img width="2357" height="1326" alt="Screenshot 2026-12-19 214849" src="https://github.com/user-attachments/assets/50eb7d87-3e46-48c3-a3fd-4c5fd20ef6bc" />

YOU NEED
- Windows PC with Python 3.13 (python.org) and Java
  (winget install EclipseAdoptium.Temurin.21.JRE)
- Your own three original APKs of the game: base, arm64 and the big data APK (get apk's by going to https://qoopy.leadrdrk.com/ and putting https://apps.qoo-app.com/en/app/6408 into the field. then, click XAPK and download the three APK's.)
- A 64-bit ARM Android phone or emulator with Android 12L or newer
  (BlueStacks: make an Android 13 instance, the default one is too old)

HOW TO PATCH
1. Unzip this folder.
2. Have the three APKs (or one .apks/.xapk) in the "input" folder.
3. Double-click patch.bat.
4. Install Gerapo_English.apk on your phone or emulator.

ON AN ANDROID PHONE INSTEAD (experimental, untested)
Needs Termux (from F-Droid) and about 6 GB free.
1. Put this zip in Download, and your APKs in Download/gerapo_apks.
2. In Termux:
   termux-setup-storage
   pkg install -y unzip
   unzip -o /sdcard/Download/gerapo_english_patcher_v1.0.zip -d ~/gerapo
   cp /sdcard/Download/gerapo_apks/* ~/gerapo/patcher/input/
   bash ~/gerapo/patcher/patch_phone.sh
A phone-patched app and a PC-patched app have different signatures, so one
cannot be installed over the other.

WARNINGS
- Uninstalling the original game erases your save. I highly recommend backing it up with a Level5 ID first, from the original unmodified game.
  Sign in on the modified game at your own risk: modified apps break the game's terms and could put that account at risk.
- Paid packs may not be purchasable or restorable in the patched app, and I recommend that you don't try at all.
- The game's terms prohibit modifying the app. Use at your own risk.

---
PEOPLE WHO WANT TO USE THE PATCHER SEPARATELY FOR THEIR OWN MODS: You can export individual assets by navigating to the directory in cmd or powershell and putting "patch.bat export [File name without extension] [2nd file] [etc.]" for images and "patch.bat export-text [File name without extension] [2nd file] [etc.]" for text.
