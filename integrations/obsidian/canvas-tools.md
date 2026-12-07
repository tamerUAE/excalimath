# ExcaliMath Canvas Tools in Obsidian

Open the Excalidraw sidepane to launch installed ExcaliMath tools from a drawing. With the optional Claude Canvas plugin enabled, the same panel opens Live Check and Good Question for the current drawing.

Copy the Canvas Tools Markdown file and SVG from `Scripts/` into the Excalidraw scripts folder, then run **ExcaliMath Canvas Tools**. The panel detects installed math scripts by filename. Equation and Shapes are proposed in #6 and #7.

Opening the panel makes no AI request. The review buttons send drawing context only when clicked, using the bridge configured in Claude Canvas.

## Claude Canvas

I built Claude Canvas as an Obsidian plugin for reviewing my own Excalidraw work. **Live Check** exports the visible drawing and sends it with available canvas text and LaTeX to a model, then shows suspected maths or reasoning mistakes and can highlight where they appear. **Good Question** suggests two questions grounded in the drawing and, when available, its parent note. I use it to ask about an assumption, a different method, or what the result implies.

I also built a separate OCR workflow alongside it. ExcaliMath's handwriting scripts can convert ink to LaTeX with local Pix2Text or SimpleTex. Claude Canvas Live Check currently uses the drawing image and canvas metadata directly. It talks to a configurable bridge URL. The reference bridge runs Claude Code, and other backends need an adapter that implements the same image and response contract.

Claude Canvas is an optional companion I maintain separately. This PR adds the sidepane entry points, with no backend dependency for the equation, graph, or shape tools.
