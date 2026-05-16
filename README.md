# ShilpaKala 🏺

**Digital Portfolio Assistant for Karnataka Artisans**

ShilpaKala helps wood carvers and "Gombe" makers in Channapatna, Kinnala, and across Karnataka take professional product photos — directly from their phone. It adds a "Handmade in Karnataka" brand label, professional backgrounds, and a price tag, making handcraft photos ready for luxury catalogs and social media.

---

## Features

| Feature | Description |
|---|---|
| 📷 **Guided Camera** | On-screen product frame guide for perfect angles |
| 🖼️ **Professional Backgrounds** | 4 background styles: Warm White, Wooden, Dark Slate, Fabric |
| 🏷️ **Brand Overlay** | "Handmade in Karnataka" label auto-added |
| 💰 **Price Tag** | Artisan name, material type, and price overlaid on photo |
| 🗂️ **Gallery** | Browse, share, and manage all branded photos |
| 📤 **Share** | One-tap share to WhatsApp, Facebook, or any app |

---

## Tech Stack

- **Language:** Kotlin
- **Min SDK:** 24 (Android 7.0)
- **Camera:** CameraX
- **Image Loading:** Coil
- **Architecture:** MVVM + LiveData + ViewBinding
- **Navigation:** Jetpack Navigation Component
- **Storage:** MediaStore API (Android 10+)
- **UI:** Material Components 3

---

## Project Structure

```
app/src/main/java/com/shilpakala/app/
├── ui/
│   ├── MainActivity.kt           # Bottom nav host
│   ├── camera/
│   │   ├── CameraFragment.kt     # CameraX preview + capture
│   │   ├── CameraViewModel.kt    # Capture state management
│   │   └── OverlayView.kt        # Custom product guide overlay
│   ├── gallery/
│   │   ├── GalleryFragment.kt    # Photo grid + share actions
│   │   ├── GalleryViewModel.kt   # MediaStore queries
│   │   └── GalleryAdapter.kt     # RecyclerView adapter
│   └── onboarding/
│       ├── SplashActivity.kt     # Launch screen
│       └── OnboardingActivity.kt # First-time artisan profile setup
├── data/
│   ├── model/PhotoItem.kt
│   └── repository/PreferencesRepository.kt
└── utils/
    └── ImageProcessor.kt         # Core Bitmap processing & saving
```

---

## Getting Started

### Prerequisites
- Android Studio Hedgehog (2023.1.1) or newer
- JDK 17
- Android device / emulator with API 24+

### Clone and Run

```bash
git clone https://github.com/YOUR_USERNAME/ShilpaKala.git
cd ShilpaKala
```

Open in Android Studio → Sync Gradle → Run on device.

### Permissions Required
- `CAMERA` — to capture product photos
- `READ_MEDIA_IMAGES` — to display gallery (Android 13+)

---

## How It Works

1. **Onboarding** — artisan enters their name, craft type, and town. Saved to SharedPreferences.
2. **Camera** — CameraX `PreviewView` with a custom `OverlayView` showing a product frame guide.
3. **Capture** — on tap, `ImageCapture` takes the photo as a `Bitmap`.
4. **Processing** (`ImageProcessor.kt`) — applies background, heritage badge, price tag, and brand strip using Android `Canvas` / `Paint`.
5. **Save** — writes the final JPEG to `Pictures/ShilpaKala/` via `MediaStore` (compatible Android 7–14+).
6. **Share** — `Intent.ACTION_SEND` with `FileProvider` URI.

---

## Impact Goals

- 🇮🇳 **Brand India** — elevate perceived value of Indian handicrafts
- 📱 **Digital Literacy** — teach visual branding to artisans with no design background
- 💸 **Economic Empowerment** — help artisans charge premium prices

---

## Contributing

Pull requests welcome. Please open an issue first for major changes.

---

## License

MIT License. See [LICENSE](LICENSE).

---

*Built for the MindMatrix VTU Internship Program — Project Title 10*
