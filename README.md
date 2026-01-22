# PolyGrammarly

A private writing assistant designed to help me write clearly and confidently, in both Danish and English. Inspired by Grammarly.  
The project is cross-platform, with a core engine that works on Ubuntu, macOS, or Linux, and can be integrated into an iOS keyboard, desktop app, or other UI layers.

---

## 📝 Project Description

PolyGrammarly is a personal writing assistant focused on:

- Supporting dyslexia-friendly writing
- Correcting spelling, grammar, and sentence structure
- Providing smart word and sentence suggestions
- Working in both Danish and English
- Being usable on desktop (Ubuntu, macOS) and iOS

The project is structured to separate **core language logic** from **platform-specific UI**, making development flexible and modular.

---

## 🏗️ Recommended Architecture
```
PolyGrammarly/
├── core/
│   ├── LanguageToolWrapper/       # Core engine: handles all grammar/spell checking
│   │   ├── lt_client.py / Swift   # Client to call LT server or library
│   │   ├── config/                # Language selection, rules overrides
│   │   └── tests/                 # Unit tests for LT calls
│
├── ui/
│   ├── ios/
│   │   ├── App/
│   │   │   └── SettingsUI/        # Language selection, permissions
│   │   └── KeyboardExtension/
│   │       ├── KeyboardViewController/
│   │       └── CoreBridge/        # Interfaces with LanguageToolWrapper
│   │
│   └── desktop/ (optional)
│       └── EditorApp/             # Uses same LanguageToolWrapper
│
└── README.md
```


---

## 🔄 Data Flow (Typing → Suggestions → Replacement)

[User types text in Keyboard / Editor]
            │
            ▼
     UI Layer (Keyboard / Editor)
            │
            ▼
       CoreBridge Layer
  - Converts platform text to engine format
  - Calls LanguageToolWrapper
            │
            ▼
   LanguageToolWrapper
  - Sends text to LanguageTool server / library
  - Returns:
      - Grammar errors
      - Spelling errors
      - Suggestions
            │
            ▼
     UI Layer (Keyboard / Editor)
  - Displays underlines, popups, suggestions
  - Applies corrections when selected


---

## ⚙️ Development Workflow

- **Ubuntu / Linux / macOS (core development)**
  - Develop grammar, spell checker, and suggestion engine
  - Run unit tests
  - Keep UI-independent

- **iOS App / Keyboard (macOS Xcode only)**
  - Integrate Core Engine via CoreBridge
  - Build keyboard UI
  - Handle text input/output
  - Settings and language selection

- **Desktop App (optional)**
  - Reuse Core Engine
  - Provide dyslexia-friendly editor UI
  - Works on Ubuntu or macOS

---

## 🎯 Goals

1. Make writing accessible for dyslexia
2. Support Danish + English
3. Keep core engine **cross-platform**
4. Enable keyboard and desktop apps with minimal platform-specific code
5. Testable and modular design for future expansion

---

## 💡 Notes

- The Core Engine is designed to be **platform-independent** and fully testable on Ubuntu.
- Keyboard extension development **requires Xcode on macOS**.
- Desktop apps can be implemented in **Swift, Electron, or Python** using the same core engine.
- Focus is on **private use** but can be rebranded or published later.
