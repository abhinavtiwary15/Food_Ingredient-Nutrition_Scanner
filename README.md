---
title: Food Ingredient Nutrition Scanner
emoji: 🚀
colorFrom: pink
colorTo: gray
sdk: static
pinned: false
license: mit
short_description: 'AI-powered food ingredient & nutrition scanner '
---

<div align="center">

# 🥗 NutriScan AI

**Scan any barcode. Get instant AI-powered nutritional insights.**

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart)](https://dart.dev)
[![Gemini AI](https://img.shields.io/badge/Gemini-AI%20Powered-4285F4?logo=google)](https://ai.google.dev)
[![OpenFoodFacts](https://img.shields.io/badge/OpenFoodFacts-3M%2B%20Products-339933)](https://world.openfoodfacts.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> 🏆 Built for **HackHorizon 2K26** | AI × Health × Accessibility

</div>

---

## 📖 Overview

**NutriScan AI** is a cross-platform Flutter application that lets you scan any packaged food product's barcode (or pick an image from your gallery) and instantly receive:

- A **0–100 Health Score** computed from sugar, fat, salt, and allergen data
- **AI-generated insights** from Google Gemini — personalized to your dietary profile
- A **full nutritional breakdown** sourced from the OpenFoodFacts database (3M+ products)
- **Allergen alerts** tailored to your personal health conditions
- **Voice readout** of key nutrition facts for accessibility
- A persistent **scan history** with daily tracking and average health score

---

## ✨ Features

| Feature | Description |
|---|---|
| 📷 **Barcode Scanner** | Real-time camera scan using `mobile_scanner` + ML Kit fallback |
| 🖼️ **Gallery Upload** | Pick a product image and extract barcode via on-device ML Kit |
| 🔢 **Health Score** | Evidence-based 0–100 score (sugar, fat, salt, allergens) |
| 🤖 **Gemini AI Insights** | Personalized reasons, suggestions & exercise equivalents via Gemini Flash |
| 💬 **AI Dietitian Chat** | Contextual chat with a Gemini-powered dietitian per scanned product |
| 🌍 **Multi-Language AI** | AI responses translated to your chosen language automatically |
| 🔔 **Allergen Alerts** | Detects conflicts between product allergens and your health profile |
| 🔊 **Voice Readout** | TTS (flutter_tts) reads nutritional summary aloud |
| 📊 **Daily Dashboard** | Track today's scanned items and average health rating |
| 🕓 **Scan History** | Browse all past scans with scores, stored locally via SharedPreferences |
| 🌙 **Premium UI** | Forest Green design system, glassmorphism cards, micro-animations |

---

## 🏗️ Architecture

```
lib/
├── main.dart                  # Entry point — initializes dotenv
├── app.dart                   # App-level theme, color system & routes
├── models/
│   ├── product_info.dart      # Unified product model (barcode + nutrition)
│   └── scan_record.dart       # Persisted history record
├── screens/
│   ├── splash_screen.dart     # Animated splash / onboarding
│   ├── login_screen.dart      # User profile & health condition setup
│   ├── home_screen.dart       # Dashboard with daily tracker & CTA
│   ├── scan_screen.dart       # Live camera scan + gallery import
│   ├── result_screen.dart     # Full product analysis view
│   ├── history_screen.dart    # Past scan log & analytics
│   └── chat_screen.dart       # Contextual AI dietitian chat
├── services/
│   ├── open_food_facts_api.dart   # Fetches product data from OpenFoodFacts
│   ├── gemini_service.dart        # Google Gemini AI integration
│   ├── health_score.dart          # Rule-based health scoring engine
│   ├── barcode_from_image.dart    # On-device ML Kit barcode extraction
│   ├── text_from_image.dart       # OCR via ML Kit text recognition
│   ├── voice_service.dart         # TTS wrapper (flutter_tts)
│   └── history_store.dart         # Local persistence (SharedPreferences)
└── state/
    └── session.dart               # Singleton: user profile & preferences
```

---

## 🚀 Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) ≥ 3.x
- Dart ≥ 3.x
- A **Google Gemini API Key** — get one free at [Google AI Studio](https://aistudio.google.com/app/apikey)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/abhinavtiwary15/Food_Ingredient-Nutrition_Scanner.git
cd Food_Ingredient-Nutrition_Scanner

# 2. Install dependencies
flutter pub get

# 3. Add your Gemini API key
echo "GEMINI_API_KEY=your_api_key_here" > .env

# 4. Run the app
flutter run
```

> **Note:** The `.env` file is bundled as a Flutter asset (see `pubspec.yaml`). Never commit your real API key to version control.

---

## 🔑 Environment Variables

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

---

## 📦 Key Dependencies

| Package | Purpose |
|---|---|
| `google_generative_ai` | Google Gemini AI integration |
| `mobile_scanner` | Real-time barcode scanning |
| `google_mlkit_barcode_scanning` | Barcode detection from gallery images |
| `google_mlkit_text_recognition` | OCR for ingredient text extraction |
| `image_picker` | Gallery image selection |
| `flutter_tts` | Text-to-speech accessibility readout |
| `shared_preferences` | Local scan history persistence |
| `flutter_dotenv` | Secure `.env` API key loading |
| `google_fonts` | Premium typography |
| `http` | OpenFoodFacts API calls |

---

## 📱 Screens

| Screen | Description |
|---|---|
| **Splash** | Animated brand intro screen |
| **Login / Profile** | Set your name, dietary restrictions & language preference |
| **Home** | Daily health average, quick scan CTA, feature grid |
| **Scan** | Live camera viewer or gallery picker |
| **Result** | Full nutritional breakdown, health score arc, Gemini insights, allergen alerts, voice readout |
| **Chat** | Real-time AI dietitian conversation about the scanned product |
| **History** | Timeline of all past scans with scores and product details |

---

## 🧠 How the Health Score Works

The score starts at **100** and deductions are made based on nutritional data per 100g:

| Metric | Threshold | Deduction |
|---|---|---|
| Sugar | ≥ 15g | −50 pts |
| Sugar | ≥ 5g | −20 pts |
| Fat | ≥ 15g | −30 pts |
| Fat | ≥ 5g | −10 pts |
| Salt | ≥ 1.2g | −30 pts |
| Salt | ≥ 0.5g | −10 pts |
| Allergens | Present | −10 pts |
| Missing data | All null | Starts at 40 |

**Score Labels:** `≥70` → 🟢 Good · `40–69` → 🟡 Moderate · `<40` → 🔴 Avoid

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgements

- [OpenFoodFacts](https://world.openfoodfacts.org) for the incredible open food database
- [Google Gemini](https://ai.google.dev) for the generative AI backbone
- [ML Kit](https://developers.google.com/ml-kit) for on-device vision features
- Built with ❤️ for HackHorizon 2K26

---

<div align="center">
<sub>Made by <strong>Abhinav Tiwary</strong> · NutriScan AI © 2026</sub>
</div>
