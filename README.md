<div align="center">

# **digital-whiteboard**

## **Phoneway Digital Whiteboard 1.5.0**

**Free Windows digital whiteboard for classroom teaching, pen drawing, PDF annotation, and export.**

Phoneway Digital Whiteboard is a native offline Windows x64 app from Phoneway Technical Institute. Teach, draw, annotate PDFs, and export PNG or PDF from a portable EXE.

**Repository:** **[Phoneway/digital-whiteboard](https://github.com/Phoneway/digital-whiteboard)**

[![Download EXE](https://img.shields.io/badge/DOWNLOAD-EXE-D4AF37?style=for-the-badge&logo=windows&logoColor=111111)](https://github.com/Phoneway/digital-whiteboard/releases/latest)
[![All Phoneway tools](https://img.shields.io/badge/ALL-PHONEWAY%20TOOLS-111111?style=for-the-badge&logo=github&logoColor=D4AF37)](https://github.com/Phoneway/phoneway-open-source)
[![MIT License](https://img.shields.io/badge/LICENSE-MIT-D4AF37?style=for-the-badge)](LICENSE)

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-111111?style=for-the-badge&logo=windows&logoColor=D4AF37)
![C++](https://img.shields.io/badge/C%2B%2B-20%20Win32-111111?style=for-the-badge&logo=cplusplus&logoColor=D4AF37)
![Release](https://img.shields.io/github/v/release/Phoneway/digital-whiteboard?style=for-the-badge&color=D4AF37&labelColor=111111)

![Phoneway Digital Whiteboard classroom app](docs/screenshots/app.png)

</div>

## Features

- Classroom and editor workspaces
- Pen, eraser, shapes, text, images, ruler, and laser pointer
- PDF import, PNG/PDF export, undo/redo, and local recovery
- Mouse, pen, and touch drawing
- Dark theme and Light toggle
- Portable EXE for Windows 10 x64, Windows 11 x64, and later Windows

## Download

Get `PhonewayDigitalWhiteboard.exe` from [GitHub Releases](https://github.com/Phoneway/digital-whiteboard/releases/latest).

## FAQ

**Does it need an installer?** No. The release is a portable Windows EXE.  
**Can I annotate a PDF?** Yes. Import PDF pages, draw over them, and export.  
**Which Windows versions are supported?** Windows 10 x64, Windows 11 x64, and later Windows.

## Keywords

Windows digital whiteboard, classroom whiteboard software, free teaching whiteboard, PDF annotation Windows, Phoneway Digital Whiteboard.

---


Open `PhonewayDigitalWhiteboard.exe` to start in the full-screen Classroom workspace with a black board. The bottom dock gives direct access to pen, eraser, shapes, text, images, classroom tools, undo/redo, backgrounds and page navigation. Select Pen for three brush modes, five thickness presets, 24 ink colors and a custom color. Select Board for six paper colors, plain/grid/ruled patterns and a custom background. A new classroom page inherits the selected paper color and pattern. Click Screen or press F11 to toggle fullscreen; click Editor or press F10 to switch between the classroom and the detailed editor. The Tools menu moves the dock to the opposite edge. Escape dismisses a tool panel or exits fullscreen. This workspace uses native per-monitor DPI rendering. An explicit `--workspace editor` launch opens the compatibility editor; `--workspace window` starts the classroom in a window.

Open `PhonewayDigitalWhiteboard.exe`. Draw using a mouse, pen or supported touch input. Choose Pen or Eraser, or select brush, highlighter, line, arrow, rectangle, ellipse, triangle, text, sticky note or temporary laser pointer from the tool selector. Move object, Scale object and Rotate object select a visible drawing by clicking its outline or an image/annotation by clicking inside its bounds. Drag to apply the transformation. Horizontal movement controls scale or rotation, and translations follow the pointer. Object changes support undo/redo and are saved. Compass circle uses the initial point as center and the dragged distance as its radius. Measure distance/angle reports logical pixels and angle from the horizontal. Ruler and protractor guides show live ticks and arcs while dragging. Bring to front and Send to back change the selected object stacking order, preserving undo, redo and save/reopen. Class tools opens an actual arithmetic calculator or captures the current monitor, with confirmation, as a new annotation page. Screen capture produces a static screenshot scaled to the canvas. Screen access and any saved screenshot stay local; no captured image is uploaded. The Page dropdown displays thumbnails and selects any page. Select a color and use the brush-size slider (2–50 logical pixels; eraser uses four times the brush width). Type annotation text before clicking to place text or a sticky note. Insert image accepts supported PNG/JPEG/BMP images. Select the page background color and plain, grid or ruled pattern. Undo and Redo apply to the current page. Clear asks for confirmation and can be undone. Add, duplicate, move and navigate pages. Use Zoom +/−, Fit canvas, mouse wheel zoom and middle-button panning. F11 enters presentation mode and Escape returns to the window. The toolbar can be moved to the top or bottom. Set a duration in minutes and Start/Pause/Resume the classroom timer.

Save creates a `.pwb` Phoneway whiteboard document containing pages, drawing history, backgrounds, annotations and embedded images. PWB6 saves include undoable vector, image and text replacement and stacking records and retain compatibility when opening PWB1/PWB2/PWB3/PWB4/PWB5 source documents. Open reopens a document. New creates another document. Import PDF uses the Windows PDF renderer to render 1–20 pages per operation as page images; draw or add annotations over these pages. The imported PDF is not modified. An unsaved document is copied to local recovery storage every ten seconds while idle; on startup the toolkit offers to recover the copy. Successful save clears the owned recovery copy. PNG exports the current page at 1800×1050 pixels. PDF exports all pages; simple opaque drawing pages use vector strokes, while pages with images, annotations, patterned backgrounds or translucent drawing use rendered page images to preserve appearance. Ctrl+S saves, Ctrl+O opens, Ctrl+Z/ Ctrl+Y undo/redo and F1 shows help.

The default recovery path is under `%LOCALAPPDATA%\Phoneway\Whiteboard\recovery.pwb`. For isolated local test sessions, command-line options `--document <path>` and `--recovery <path>` select explicit paths. The current document supports up to 100 pages, 100,000 drawing records and 5,000,000 points within the file format's total storage limits. Redo history is held in memory; saved documents preserve active history. Use a separate directory for isolated concurrent test sessions.

## Build and verification

Run `powershell -File .\build.ps1` with CMake, Visual Studio C++ and Windows SDK. The executable is in `build\Release\PhonewayDigitalWhiteboard.exe`. Run `powershell -File .\tests\ui-smoke.ps1` for native window drawing, save, reopen and recovery verification. The application links the static C++ runtime and Windows GDI+, without third-party runtime dependencies.

Verified with MSVC 19.51.36260.0, Windows SDK 10.0.26100.0 and CMake 4.4.4. 79 engine tests and 30 actual UI checks passed, including native PDF import, annotation save, page reorder, timer and presentation. The initial UI harness had startup-window timing and path-quoting failures; later a full-page image boundary rounding error was fixed and retested. PNG pixels were decoded through GDI+ and PDF renders were tested through the Windows native PDF API ([documentation](https://learn.microsoft.com/en-us/uwp/api/windows.data.pdf.pdfpage.rendertostreamasync)). The classroom was captured at a native 3840×2160 resolution on the development desktop and the dock and palettes were checked by the UI harness. Physical stylus/touch, separate classroom-panel hardware, interruption-recovery acceptance and clean Windows 10 and Windows 11 acceptance remain outstanding. Freehand vectors/shapes, embedded images, text and sticky notes support selection, move, scale, rotation, undo and redo. Compass, ruler and protractor guides, classroom arithmetic, confirmed screen capture annotation and object stacking are available. The display-capture engine was verified with a deterministic native test surface; capture of the owner’s physical desktop was not performed. Infinite canvas, editing original PDF objects, live transparent desktop drawing and a named layer management panel remain unsupported. This local development executable is unsigned.

Select Board to apply Dots or Iso grid. These styles persist in saved projects. Use this version to reopen projects containing the new styles.

In the classroom, close the floating panel and press Page Up or Page Down to change pages. Navigation stops at the first and last page.
