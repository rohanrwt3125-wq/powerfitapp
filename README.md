# PowerFit - Your Personal Fitness Coaching App

A Flutter project designed for modern fitness coaching.

## 🚀 Deployment Guide

### Prerequisites
1. **Flutter SDK**: Ensure you have Flutter installed. [Install Flutter](https://docs.flutter.dev/get-started/install)
2. **Git**: Ensure Git is installed. [Install Git](https://git-scm.com/downloads)
3. **Vercel Account**: Sign up at [vercel.com](https://vercel.com/signup).

### Option 1: Deploy with Vercel for Git (Recommended)

1. **Push to GitHub**:
   - Create a new repository on GitHub.
   - Initialize git in this folder:
     ```bash
     git init
     git add .
     git commit -m "Initial commit"
     git branch -M main
     git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
     git push -u origin main
     ```

2. **Connect to Vercel**:
   - Go to [Vercel Dashboard](https://vercel.com/dashboard).
   - Click **Add New** > **Project**.
   - Import your GitHub repository.
   - Vercel should automatically detect Flutter. If not, configure:
     - **Framework Preset**: Flutter (or Other)
     - **Build Command**: `flutter build web --release`
     - **Output Directory**: `build/web`
   - Click **Deploy**.

### Option 2: Manual Deployment (Vercel CLI)

1. Install Vercel CLI:
   ```bash
   npm i -g vercel
   ```

2. Build the project:
   ```bash
   flutter build web --release
   ```

3. Deploy:
   ```bash
   vercel
   ```
   Follow the prompts. Use `build/web` as the directory to deploy when asked.

## 🛠 Local Development

To run the app locally:

```bash
flutter run -d chrome
```

## 📂 Project Structure

- `lib/`: Contains the Dart code.
- `web/`: Contains the web entry point and assets.
- `pubspec.yaml`: Manages dependencies.
