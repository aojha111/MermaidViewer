MERMAID VIEWER  -  offline diagram viewer
=========================================

Renders Mermaid diagrams (.mmd, .mermaid, or ```mermaid blocks inside .md)
entirely on your computer. No internet connection or installation needed.

FOLDER CONTENTS
  MermaidViewer.vbs       Launcher (double-click, or drop a file onto it)
  Install-Shortcut.vbs    Creates Desktop + Start Menu shortcuts with the icon
  app\viewer.html         The viewer page
  app\lib\mermaid.min.js  Mermaid 11.16.1, bundled locally (no CDN)
  app\icon.ico            Application icon
  app\sample.mmd          Example diagram

USING IT
  1. Double-click Install-Shortcut.vbs once (optional, for the icon shortcut).
  2. Start "Mermaid Viewer" from the Desktop or Start Menu, or double-click
     MermaidViewer.vbs.
  3. Type or paste Mermaid code on the left; the preview updates as you type.
  4. Open a file with the Open button, Ctrl+O, or by dropping it on the window.
  5. Export the diagram with Export SVG or Export PNG.

OPEN A FILE DIRECTLY
  - Drag a .mmd or .md file onto MermaidViewer.vbs, or
  - Right-click a file > Open with > Choose another app > browse to
    MermaidViewer.vbs (tick "Always" to make it the default).

KEYBOARD
  Ctrl+O  open file        Ctrl++ / Ctrl+-  zoom
  Tab     indent (two spaces) inside the editor

REQUIREMENTS
  Windows 10 or 11. Microsoft Edge (preinstalled) or Google Chrome gives the
  app-style window; otherwise the viewer opens in your default browser.

NOTES
  - Temporary page files are written to %TEMP%\MermaidViewer and removed after one day.
  - PNG export can be blocked for some diagrams that use special text
    rendering; if so, use SVG.
  - Keep the folder structure intact: the viewer loads lib\mermaid.min.js
    relative to the app folder.
  - To remove: delete the folder and the two shortcuts (Desktop and
    Start Menu > "Mermaid Viewer").
