# KU360 Mobile Application

KU360 is a comprehensive mobile application designed for students and faculty of Kathmandu University (KU). Built with **Flutter**, it provides a seamless user experience for accessing course materials, routines, notices, and personal profiles.

## 🚀 Tech Stack & Libraries

- **Framework:** Flutter / Dart
- **State Management:** Riverpod (`flutter_riverpod`, `riverpod_annotation`)
- **Networking:** Dio & HTTP (`dio`, `http`)
- **Local Storage:** Shared Preferences
- **Environment Management:** `flutter_dotenv`
- **UI Components:** `cupertino_icons`, `iconsax`, `google_nav_bar`, `smooth_page_indicator`
- **Other:** `flutter_pdfview` for document viewing, `url_launcher`

## 📱 Features

- **Authentication:** Secure login and registration.
- **Onboarding Experience:** Smooth onboarding for new users.
- **Dashboard:** Access notices, courses, and daily routines.
- **Academics:** Browse chapters and course materials directly in the app.
- **Profile:** Manage user information.

## 🛠️ Getting Started

Follow these steps to set up the project locally.

### Prerequisites

Ensure you have the following installed:
- [Flutter SDK](https://flutter.dev/docs/get-started/install) (version ^3.6.0)
- [Dart SDK](https://dart.dev/get-dart)
- Android Studio / Xcode for device simulation
- A running instance of the `ku360_backend` API.

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/ku360.git
   cd ku360
   ```

2. **Install packages:**
   ```bash
   flutter pub get
   ```

3. **Environment Setup:**
   Create a `.env` file at the root of the project by copying the example:
   ```bash
   cp .env.example .env
   ```
   Open the `.env` file and replace `SERVER_URL` with the IP address of your local machine where the backend is running.

4. **Code Generation:**
   Because the app uses Riverpod generators, run the build runner to generate necessary files:
   ```bash
   dart run build_runner build -d
   ```

5. **Run the App:**
   Connect a device or start an emulator, then run:
   ```bash
   flutter run
   ```

## 🛡️ Security
Ensure your `.env` file is never checked into source control. It has been appropriately added to the `.gitignore` to prevent accidental uploads.
