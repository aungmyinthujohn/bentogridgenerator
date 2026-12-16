# Bento Grid Generator

**Live Demo:** https://aungmyinthujohn.github.io/bentogridgenerator/
<img width="1268" height="942" alt="image" src="https://github.com/user-attachments/assets/2032a91f-9d8e-43c2-81b7-9aae07365bf8" />


A self-contained, single-file visual studio for designing modular bento layouts, moodboards, interactive websites, motion graphics, and multi-board presentation decks.

## Importing & AI Workflows

Bring existing projects, web layouts, or raw media straight into the canvas:

* **Open Projects (`.json`)**: Load saved multi-board `.json` project files with all boards, typography, colors, motion settings, and embedded media intact.

* **Import HTML (`.html` / `.htm`)**: Open previously exported Bento HTML pages or custom/AI-generated HTML layouts directly into the editor to tweak and re-export.

* **Drag-and-Drop Media**: Drop `PNG`, `JPEG`, `WebP`, `GIF`, `MP4`, or `WebM` files onto any card—or drop multiple files anywhere on the canvas to auto-arrange them into a balanced grid.

* **AI Guide (`.md`)**: Download the built-in **JSON Guide (.md)** or **HTML + Media Guide (.md)** from the top bar and share it with an AI assistant to generate complete, ready-to-import multi-board `.json` or self-contained `.html` files.

## Responsive & Interactive Workspace

Design at your exact target dimensions with real-time layout controls and interactive card states:

* **Flexible Canvas & Grid Geometry**: Switch between `16:9`, `9:16`, `1:1`, `4:5`, `21:9`, or custom pixel dimensions. Toggle between **Square** and **Stretch** grid cells (`2×2` up to `24×24`), and fine-tune **Grid Gap**, **Padding**, and **Corner Radius**.

* **Direct Canvas Editing**: Drag and resize cards on the grid, `Shift+click` to multi-select, **Group / Ungroup** cards, and click text directly on any card for inline typography editing.

* **Media Framing Mode**: Double-click or use the framing controls to adjust **Fill / Fit**, zoom scale, and focal position (`X%`, `Y%`) inside any card.

* **Multi-Board & Multi-File Tabs**: Manage multiple boards per project in **Tabs** or **Scroll** view, keep multiple files open in the top tab bar (`Untitled.json`, `Showcase.json`, or `+` new tabs), and rely on automatic **IndexedDB** autosave.

* **Interactive Card Actions**: Configure each card's **On Click** behavior to either open **In Lightbox** (displaying high-res media plus speaker notes/captions) or **Open URL** (acting as a live web link).

## Presenting

Turn your boards into a full-screen, animated presentation without leaving the app:

* **Presentation Mode**: Launch **Start Presentation** from the **Export → Present** tab to step through your boards full-screen.

* **Intro Motion & Transitions**: Choose from intro animations (such as *Scroll Reveal*, *Pop Scale*, *Cascade*, *Wave*, *Split Slide*, *Stagger Fade*, *Zoom Reveal*, *Radial Burst*, and more) and board transitions (*Fade*, *Slide*, *Zoom*, *Flip*, or *None*).

* **Auto Slideshow**: Set automatic slide timing (`3s`, `5s`, `8s`, `10s`, `15s`, or custom seconds) for hands-free demos and kiosks.

* **Speaker Notes & Lightbox Captions**: Add per-card captions/notes that stay hidden on the grid and appear when inspecting cards in the Lightbox.

## Making Your Own Website

Publish your bento grid as a standalone, responsive website with zero build tools required:

* **Export HTML**: Generates a single, self-contained `.html` file with all layouts, typography, themes, animations, interactive **Lightbox** / **Open URL** behaviors, and media embedded—ready to open locally or deploy to GitHub Pages, Netlify, Vercel, or any web host.

* **Export ZIP**: Packages your interactive HTML site alongside a separate media folder, ideal when your project includes large MP4/WebM videos or heavy media assets.

* **Responsive & Self-Contained**: Exported sites adapt cleanly across screen sizes and preserve multi-board navigation, intro motion, and clickable card links.

## Exporting & PDF

Export a single board (**Current**), all visible boards (**All**), or a custom selection (**Select**) across static, layered, and motion formats:

### PDF Export

* **Pixel-Accurate PDF**: **Export PDF** renders a crisp document matching your live Bento Grid preview—preserving exact card geometry, typography, gradients, shadows, and media.

* **Multi-Page Decks**: When multiple boards are selected, **Export PDF** automatically combines them into a single multi-page PDF document.

### Other Export Formats

* **Image (`PNG` & `PSD`)**:

  * **Export PNG**: High-resolution raster export at `1×`, `2×`, or `4×` scale.

  * **Export PSD (Layers)**: Layered Photoshop file for further post-production.

* **Video (`MP4`) & Animated `GIF`**:

  * Configure **Duration**, **Hold** time, **FPS**, and **Quality** presets (`Low`, `Medium`, `Big`) to render animated bento grids with live preview before exporting.
