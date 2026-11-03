SOLAR SYSTEM WEB AR — BEGINNER SETUP
====================================

FILES
- index.html: The entire website, including 3D preview and Android WebXR tabletop placement.
- README.txt: These instructions.

YOU DO NOT NEED UNITY FOR THIS WEB VERSION.
The planets and rings are generated in JavaScript. You can replace their textures later with your own Unity images.

FREE HTTPS HOSTING — GITHUB PAGES
1. Go to https://github.com and create/sign into a free account.
2. Click + (top right) > New repository.
3. Repository name: solar-system-ar. Set visibility to Public, then Create repository.
4. Click Add file > Upload files. Upload index.html (README.txt is optional).
5. Click Commit changes.
6. Open Settings > Pages.
7. Under Build and deployment, select Deploy from a branch; choose main and /(root), then Save.
8. Wait for GitHub Pages to publish. Your link will look like:
   https://YOUR-USERNAME.github.io/solar-system-ar/
9. On an ARCore-compatible Android phone, open the link in Chrome, tap START AR,
   allow access, scan a well-lit textured table, and tap when the cyan reticle appears.

COMPATIBILITY
- Android Chrome + ARCore-compatible phone + Google Play Services for AR + HTTPS.
- Mac/desktop browsers can use the non-AR 3D preview, not the real-world camera experience.
- This is not Unity WebGL and does not use AR Foundation or C# scripts.
- WebXR starts AR only after a user taps the START AR button.
- A working internet connection is required to load the Three.js library from a CDN.

TROUBLESHOOTING
- 'AR NOT SUPPORTED': Check ARCore phone support, Chrome, Google Play Services for AR and HTTPS.
- No cyan ring: Scan a well-lit, textured horizontal surface and move slowly.
- No planet placement: Wait for the cyan ring and tap the screen.
- Site doesn't load: Make sure index.html is in the published repository root.
- To replace the solar system's appearance with your own Unity textures, ask for the texture-integration step.

IMPORTANT: The source code is a starter implementation and has not been tested on your specific phone.
