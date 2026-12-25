# Duo Camera (free Home Screen web app)

A browser-based camera app designed for iPhone. It supports switching between front and rear cameras, photo capture, video recording, a zoom control, a best-effort exposure control, and a tap-to-focus request where the browser exposes those controls.

## Important iPhone/Safari limitations
- Camera access requires HTTPS and a user gesture.
- Safari does not expose every native camera control. Flash, optical zoom, exposure compensation and tap-to-focus may be unavailable on a given iPhone/browser build.
- The zoom slider falls back to a digital crop when hardware zoom is not exposed.
- Photo/video export uses the iOS share sheet when available. Choose **Save Image** or **Save Video** to put the capture in Photos. Otherwise it downloads the file.
- iOS Home Screen web apps may ask for camera permission again after relaunch. If camera access is unreliable in standalone mode, open the same HTTPS URL in Safari instead.
- The app adapts to the display's current orientation; iOS Safari may not honor a forced landscape lock.
- While the app is backgrounded, it stops the camera stream for privacy and battery use. Tap OPEN CAMERA when returning.

## Publish free with GitHub Pages
1. Create a **public** GitHub repository named `duo-camera`.
2. Upload `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, and `icon-512.png` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. The site URL will look like `https://YOUR-USERNAME.github.io/duo-camera/`.
6. Open that URL in Safari on the iPhone, tap Share → Add to Home Screen. Leave **Open as Web App** enabled, then tap Add.
7. Launch Duo Camera and tap **OPEN CAMERA**. Allow camera access. Switch to VIDEO and allow microphone access if prompted.

GitHub Pages is free for public repositories and serves sites over HTTPS. The repository itself will be public, so do not upload private information.
