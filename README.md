🎮 Bloxd.io pilot

Created by Krishna Tyagi
https://mekrishnatyagi.vercel.app/

A customizable, interactive gaming HUD for Bloxd.io, built entirely with JavaScript. This bookmarklet enhances the in-game experience with a 3D keyboard and mouse overlay, automatic input visualization, click tracking, custom health indicators, and configuration management.
------------------------------------------------------------------------------------------------------------------------------------------
✨ Overview
Bloxd.io Advanced Custom HUD is a browser-based JavaScript customization tool designed to improve gameplay visibility and provide a more personalized gaming interface.

It creates a floating, interactive HUD directly on top of the game, displaying keyboard inputs, mouse activity, and health information through animated visual elements.

The entire project runs through a JavaScript bookmarklet without requiring a separate application or installation.
------------------------------------------------------------------------------------------------------------------------------------------
🚀 Features

1. Interactive 3D Gaming HUD
Real-time WASD key visualization.
Spacebar input tracking.
Left Mouse Button (LMB) and Right Mouse Button (RMB) indicators.
Animated 3D-style key effects.
Glassmorphism-inspired interface.
Dynamic lighting, shadows, and depth effects.
Smooth animations and visual feedback.

2. Automatic Input Visualization
Detects keyboard inputs in real time.
Highlights active movement keys.
Tracks mouse button activity.
Displays visual feedback whenever inputs are detected.
Automatically resets manual input indicators when the browser loses focus.

3. Auto Clicker System
Separate LMB and RMB auto-click modes.
Toggle-based activation.
Visual indicators for active auto-click modes.
CPS (Clicks Per Second) tracking.
Automatic clicking intervals.

4. Hold Click System
Independent LMB and RMB hold modes.
Toggle-based activation.
Visual indicators for active hold states.
Simulated mouse input events.

5. HUD Customization
Drag-and-drop HUD positioning.
Right-click resizing.
Adjustable HUD scaling.
Automatic screen-corner positioning.
Persistent position and scale settings.
Responsive layout calculations.

6. Advanced Visual Effects
Animated particle effects.
Shockwave animations.
Mouse movement-based 3D tilt.
Movement-based HUD rotation.
Button press recoil animations.
Dynamic visual feedback based on click activity.

7. Custom Health Bar
Pixel-art heart indicators.
Automatic health bar detection.
Health percentage. 
20-segment health visualization.
Damage animations.
Healing animations.
Floating damage particles.
Healing particle effects.
Low-health panic animations.
Automatic hiding when game menus are detected.

9. Configuration Management

The HUD includes four configuration controls:

Control -	Function: 
EXP -	Exports HUD configuration

SAV	- Saves game control settings

IMP	- Imports an existing configuration

RST	- Resets session data while preserving selected saved settings


Configuration features include:

JSON-based configuration storage.

Base64 configuration encoding.

Clipboard export and import.

Local storage persistence.

Backup storage using window.name.

HUD position and scale restoration.

------------------------------------------------------------------------------------------------------------------------------------------
⌨️ Keyboard Shortcuts

Shortcut	-  Function

W / A / S / D -	Movement visualization

SPACE	- Jump visualization

Q	- Toggle LMB auto-click

E	- Toggle RMB auto-click

R	- Toggle LMB hold

F	- Toggle RMB hold

↑	- Toggle automatic W input

←	- Toggle automatic A input

↓	- Toggle automatic S input

→	- Toggle automatic D input

SHIFT - Toggle automatic SPACE input

------------------------------------------------------------------------------------------------------------------------------------------
🖱️ Mouse Controls

Left-click and drag: Move the HUD.

Right-click: Enter HUD resizing mode.

Right-click and drag: Adjust HUD size.

Right-click release: Save the updated size and position.

------------------------------------------------------------------------------------------------------------------------------------------
🛠️ Technologies Used

JavaScript (ES6+) – Core functionality and logic.

HTML5 – Dynamic HUD structure.

CSS3 – Styling, animations, transitions, and 3D effects.

Canvas API – Particle effects and pixel-art health indicators.

DOM API – Game interface interaction and element detection.

Local Storage API – Persistent configuration storage.

Session Storage API – Session data management.

Clipboard API – Configuration export and import.

RequestAnimationFrame – Smooth animation rendering.

KeyboardEvent / MouseEvent APIs – Input simulation and visualization.

------------------------------------------------------------------------------------------------------------------------------------------


### 👨‍💻 Developer's Personal Experience

I personally use Bloxd.io Pilot on temporary accounts rather than my main account.

During my gameplay and testing, one of my temporary accounts got banned after clicking RESET. I simply switched to a new temporary account and continued playing.

**My recommendation:** If you want to try Bloxd.io Pilot, use a temporary account instead of your main account.

I don't recommend risking your personal account for a third-party customization tool.

**Use it at your own discretion.**

------------------------------------------------------------------------------------------------------------------------------------------

📦 Installation

Open your browser.

Navigate to Bloxd.io.

Create a new browser bookmark.

Edit the bookmark.

Set its URL to the JavaScript bookmarklet code provided in this repository.

Save the bookmark.

Open Bloxd.io and click the bookmark to activate the HUD.

------------------------------------------------------------------------------------------------------------------------------------------
⚙️ How It Works
The project consists of several independent systems working together:

HUD Initialization: Dynamically creates the HUD interface and attaches it to the game page.

Input Detection: Listens for keyboard and mouse events to update visual indicators.

HUD Positioning: Calculates screen coordinates and maintains saved positioning.

Animation Engine: Uses requestAnimationFrame() to render smooth 3D transformations and particle effects.

Health Detection: Searches the game's DOM for potential health indicators and converts detected health values into pixel-art hearts.

Configuration System: Saves, exports, imports, and restores user preferences.

------------------------------------------------------------------------------------------------------------------------------------------
🔒 Data & Privacy
The script uses browser storage to maintain HUD settings and game-related configuration values.

No external backend is required.
No account system is included.
Configuration exports are generated locally.
The script does not intentionally transmit configuration data to an external server.
------------------------------------------------------------------------------------------------------------------------------------------
⚠️ Disclaimer
This is an unofficial, community-developed customization project and is not affiliated with, endorsed by, or associated with Bloxd.io.

Some functionality may be restricted by browser security policies or game updates.
------------------------------------------------------------------------------------------------------------------------------------------
🤝 Contributing
Contributions, suggestions, and bug reports are welcome!

If you want to improve the project, feel free to mail.
------------------------------------------------------------------------------------------------------------------------------------------
👨‍💻 Developer

Krishna Tyagi
Creator and developer of Bloxd.io pilot.
🌐 Website: https://mekrishnatyagi.vercel.app/
Built with ❤️ and JavaScript by Krishna Tyagi.
------------------------------------------------------------------------------------------------------------------------------------------
© Copyright & Usage Restrictions

Copyright © 2026 Krishna Tyagi. All rights reserved.

This project and its source code are the intellectual property of their respective author.

No permission is granted to copy, modify, redistribute, republish, or commercially exploit this code without prior written permission from the copyright holder.

Viewing this repository does not grant permission to reuse its source code.
------------------------------------------------------------------------------------------------------------------------------------------



