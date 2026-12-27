# Dijon VR — Prototype 1.0

This is an early WebXR blockout for Meta Quest Browser.

## What works in this prototype
- WebXR immersive entry (Enter VR)
- Simple drivable car with forward/reverse/steering/brake
- Cockpit and chase camera toggle
- Free-drive mode and a clearly-labelled demo destination mode
- A stylised, approximate Place de la Libération-inspired test square

## Important limitations
- This is NOT a surveyed or navigable Dijon map.
- Buildings and roads are placeholder geometry, not Google Maps data.
- The GPS button is only a demo marker; it does not calculate real routes.
- Physics, traffic, pedestrians, mirrors, sound, and true vehicle interiors are not implemented yet.
- It requires an HTTPS-hosted page to enter WebXR in Meta Quest Browser.
- A native Quest APK and Google Photorealistic 3D Tiles integration are later milestones. Google/Cesium terms and attribution must be followed.

## Run on Quest
1. Upload `index.html` to an HTTPS static host (for example a GitHub Pages site).
2. Open that HTTPS page in Meta Quest Browser.
3. Press **Enter VR**.
4. Point a controller at the floating control panel and press the trigger. Desktop keyboard controls are also available for testing.

## Controls
- W / Up: accelerate
- S / Down: reverse
- A / Left: steer left
- D / Right: steer right
- Space: brake
- Switch camera: cockpit / chase view
- Free drive / GPS demo: toggles a demo destination marker only
