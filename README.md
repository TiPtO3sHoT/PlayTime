# PlayTime Desktop

A Windows-inspired, gaming-focused desktop prototype designed to run as a web app in a browser.

## Included
- Desktop shortcuts, Start menu, taskbar and clock
- Draggable, resizable, minimize/maximize/close application windows
- File Space, Game Center, Web & Cloud, Settings, Notes and Controller Setup
- Notes and accent preference saved in browser local storage
- Built-in Neon Runner mini-game
- Keyboard shortcuts: F1 opens Start, Esc closes Start, Alt+Tab cycles windows
- Experimental Gamepad API detection and left-stick cursor emulation
- Hardware Diagnostic: WebGL 1/2, WebGPU, WebAssembly, Canvas 2D, JavaScript timing, gamepad API, keyboard/mouse events, Web Audio, and a short canvas frame-rate benchmark

## Publish with GitHub Pages
1. In the repository, open **Settings → Pages**.
2. Choose **Deploy from a branch**, branch **main**, folder **/(root)**, then Save.
3. GitHub Pages availability depends on repository visibility and your GitHub plan. Keep the repository public if required by your current Pages plan.
4. After deployment, the URL will be `https://TiPtO3sHoT.github.io/PlayTime/`.

## PS4 compatibility notes
This is a browser app, not a native PS4 application or operating system. The PS4 browser may have limited support for modern CSS, JavaScript, pointer events, and the Gamepad API. Controller support must be tested on the console. This page cannot access protected PS4 storage, install PKG files, launch native PS4/PC games, or make unsupported cloud-gaming services work. Cloud services have their own device/account/subscription requirements.

Open **Hardware Test** from the desktop or Start menu on the PS4 to measure what its browser exposes. Results are browser-level tests, not proof of unrestricted hardware access. A missing API cannot be enabled by webpage code. Test in a modern browser first, then compare with the PS4 browser.