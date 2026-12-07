# ExcaliMath in Obsidian

Author LaTeX beside an Excalidraw drawing, pick expressions from the library, and load selected equations to edit them in place.

Install Obsidian's Excalidraw and Excalidraw Extras plugins, enable **MathJax to SVG**, and copy `Scripts/ExcaliMath Equation.md` and its SVG icon into your configured Excalidraw scripts folder. Run **ExcaliMath Equation** from the script controls with a drawing open.

This adapts the core expression library to Excalidraw Automate and native LaTeX elements. It does not require the React app, KaTeX or an AI service. The optional `Excalidraw/Scripts/lib/mathpen-settings.json` can set `tint` and `tintMocha`; absent settings use black on light canvases and Catppuccin text on Mocha canvases.

Tested in an isolated vault with Obsidian 1.15.0 and Excalidraw 2.27.4. Mobile and popout windows have not been exercised. Screenshot content is a demo drawing.
