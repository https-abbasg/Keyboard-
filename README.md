# MYRA Keyboard (standalone)

- `keyboard/`  : keyboard code, themes, sounds. 30 English + 13 Urdu fonts (`KbFonts.kt`),
                 scrollable full-word suggestions + related emoji pictures (`KbSuggest.kt`, `KbEmojiSuggest.kt`)
- `ui/`        : animated splash + home (picture box, 2 keyboard buttons, WhatsApp contact)
- `ui/SecureArt.kt` : the home picture, hidden inside the code (not a res/ png).
                 Change it with:  `python3 tools/embed_image.py my_picture.png`

Build: `./gradlew assembleDebug` (JDK 17, Android SDK 35).
