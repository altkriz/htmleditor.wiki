*KrizVibe Editor — Official Documentation & Wiki*

A lightweight, browser-based AI code playground and IDE powered by Monaco
Editor, instant sandboxed preview, and multi-file code injection.

📖 Overview

KrizVibe Editor is a client-side web development playground designed to make
prototyping and web experimentation immediate and interactive.

It unifies:

  - Triple-Model Monaco Editor (HTML, CSS, JavaScript)
  - Isolated Sandboxed Live Preview
  - KrizVibe AI Assistant (Natural Language to Web Code)
  - Private Client-Side Project Storage (localStorage)
  - Single-File Bundler & Exporter

Everything runs directly in the browser with zero build configuration required.

🌟 Core Features

1. KrizVibe AI Assistant

The built-in assistant translates natural language prompts into complete,
runnable web components or entire web pages.

  - Multi-Tab Generation: Produces unified HTML structure, CSS styling, and
    JavaScript logic simultaneously.
  - Context Awareness: Reads the current active code buffer in your editor to
    make progressive edits and updates.
  - Client-Side Extraction: Parses and maps incoming code blocks directly into
    their designated Monaco editor instances without page reloads.

2. Triple Monaco Editor Engine

Powered by the VS Code core (monaco-editor):

  - Full syntax highlighting, auto-closing tags, and bracket-pair colorization.
  - IntelliSense autocompletion and error diagnostics.
  - Independent models for HTML, CSS, and JS with zero context contamination.
  - Custom Obsidian-Glow dark theme optimized for readability.

3. Isolated Live Preview

  - Real-Time Hot Reloading: Changes are compiled and injected using debounced
    background updates.
  - Sandboxed Execution: The preview executes inside a secure iframe
    (sandbox="allow-scripts allow-modals allow-forms"), isolating user scripts
    from parent window storage and cookies.
  - Popout Mode: Test responsive designs or fullscreen apps in an independent
    browser tab with one click.

4. Zero-Cloud Local Storage

All project data is stored entirely on the client side:

  - Privacy First: No user accounts, passwords, or tracking databases.
  - Session Auto-Drafting: Current progress is automatically preserved across
    refreshes.
  - Project Manager: Save, inspect, switch, and delete multiple named projects
    from the sidebar.

🖥️ UI Architecture & Layout

+-------------------------------------------------------------+
| App Header: Brand | Project Selector | Run | Save | Export   |
+------------------------------+------------------------------+
| Monaco Editor Pane           | Live Preview Pane            |
|                              |                              |
| [ HTML ] [ CSS ] [ JS ]      | [ URL Bar: localhost/preview ]|
| ---------------------------- | ---------------------------- |
|                              |                              |
| Line 1: <div>                | +--------------------------+ |
| Line 2:   ...                | | Sandboxed Iframe Window  | |
| Line 3: </div>               | |                          | |
|                              | +--------------------------+ |
+------------------------------+------------------------------+
| AI Drawer (Collapsible): Assistant Output & Prompt Bar       |
+-------------------------------------------------------------+

⚙️ Frontend Code Parsing & Injection

KrizVibe Editor uses a structured envelope protocol to safely split AI output
and direct it into the corresponding Monaco editor models:

1. Output Format

[HTML]
<!-- HTML code structure -->

[CSS]
/* CSS styling rules */

[JS]
// JavaScript application logic

2. Client-Side Regex Extraction Logic

The browser processes the incoming response string with standard pattern
matching:

// Extract isolated blocks
const htmlMatch = reply.match(/\[HTML\]([\s\S]*?)(?=\[CSS\]|$)/i);
const cssMatch  = reply.match(/\[CSS\]([\s\S]*?)(?=\[JS\]|$)/i);
const jsMatch   = reply.match(/\[JS\]([\s\S]*?)$/i);

// Inject extracted code into Monaco models
if (htmlMatch && htmlMatch[1].trim()) htmlModel.setValue(htmlMatch[1].trim());
if (cssMatch && cssMatch[1].trim())   cssModel.setValue(cssMatch[1].trim());
if (jsMatch && jsMatch[1].trim())     jsModel.setValue(jsMatch[1].trim());

// Trigger preview compilation
updatePreview();

⌨️ Keyboard Shortcuts

| Shortcut                                                       | Action                                 |
| :------------------------------------------------------------- | :------------------------------------- |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> / <kbd>Cmd</kbd> + <kbd>S</kbd> | Save current project to LocalStorage   |
| <kbd>Enter</kbd> (in AI Input)                                 | Send generation prompt to AI Assistant |
| <kbd>F1</kbd> (in Editor)                                      | Open Monaco Command Palette            |
| <kbd>Ctrl</kbd> + <kbd>F</kbd> / <kbd>Cmd</kbd> + <kbd>F</kbd> | Search within active editor tab        |

📦 Project Structure

htmleditor/
│
├── index.html                   # Core application, UI & Monaco logic
├── README.md                    # Repository overview & setup guide
├── LICENSE                      # Open-source MIT license
│
└── img/                         # Application branding & standard web icons
    ├── android-chrome-192x192.png
    ├── android-chrome-512x512.png
    ├── apple-touch-icon.png
    ├── favicon-16x16.png
    ├── favicon-32x32.png
    ├── favicon.ico
    └── krizvibebanner.png

🛠️ Getting Started

Local Setup

No build steps or dependencies required:

1.  Clone or download the repository.
2.  Open index.html directly in Google Chrome, Firefox, Brave, or Edge.

Web Deployment

Deploy the static folder directly to any web host or CDN:

  - GitHub Pages (Recommended)
  - Cloudflare Pages
  - Vercel / Netlify

🧰 Tech Stack

  - Core: HTML5, Modern CSS (Custom Properties, Flexbox, CSS Grid), Vanilla
    JavaScript (ES6+)
  - Code Engine: Monaco Editor
  - Typography: Space Grotesk & JetBrains Mono (Google Fonts)
  - Icons: FontAwesome v6 & Custom Favicon Manifest
  - Storage: HTML5 Web Storage API (localStorage)

📜 License

Distributed under the MIT License. Free for personal, educational, and
open-source use.

👤 Author & Maintainer

KrizVibe Editor
Created & Maintained by Kashif Raza (@altkriz)
Website: altkriz.github.io
