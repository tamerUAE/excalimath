/*
ExcaliMath — Equation panel.

Opens a persistent sidepanel tab for authoring LaTeX equations with a live
preview and a categorised expression library. Insert drops the equation onto
the canvas as a native Excalidraw LaTeX element.

Select an existing equation and press "Load selection" to edit it in place —
the replacement keeps the original's position.

Ported from https://github.com/tamerUAE/excalimath (packages/core/src/plugins/equation).
```js*/

const SCRIPT_NAME = "ExcaliMath Equation";

// ── Expression library, ported from ExcaliMath's expressionLibrary.ts ──
const EXPRESSIONS = [
  { label: "Simple fraction", latex: "\\frac{a}{b}", category: "Fractions" },
  { label: "Mixed number", latex: "2\\frac{3}{4}", category: "Fractions" },
  { label: "Nested fraction", latex: "\\frac{\\frac{a}{b}}{\\frac{c}{d}}", category: "Fractions" },
  { label: "Continued fraction", latex: "a + \\cfrac{1}{b + \\cfrac{1}{c}}", category: "Fractions" },

  { label: "Square root", latex: "\\sqrt{x}", category: "Powers & Roots" },
  { label: "nth root", latex: "\\sqrt[n]{x}", category: "Powers & Roots" },
  { label: "Exponent", latex: "x^{n}", category: "Powers & Roots" },
  { label: "Quadratic formula", latex: "x = \\frac{-b \\pm \\sqrt{b^2 - 4ac}}{2a}", category: "Powers & Roots" },

  { label: "Equation", latex: "ax + b = c", category: "Algebra" },
  { label: "System of equations", latex: "\\begin{cases} x + y = 5 \\\\ 2x - y = 1 \\end{cases}", category: "Algebra" },
  { label: "Inequality", latex: "x^2 - 4 \\geq 0", category: "Algebra" },
  { label: "Absolute value", latex: "|x - a| < \\epsilon", category: "Algebra" },
  { label: "Binomial expansion", latex: "(a + b)^n = \\sum_{k=0}^{n} \\binom{n}{k} a^{n-k} b^k", category: "Algebra" },

  { label: "Sine", latex: "\\sin(\\theta)", category: "Trigonometry" },
  { label: "Cosine", latex: "\\cos(\\theta)", category: "Trigonometry" },
  { label: "Tangent", latex: "\\tan(\\theta)", category: "Trigonometry" },
  { label: "Pythagorean identity", latex: "\\sin^2\\theta + \\cos^2\\theta = 1", category: "Trigonometry" },
  { label: "Law of cosines", latex: "c^2 = a^2 + b^2 - 2ab\\cos(C)", category: "Trigonometry" },

  { label: "Limit", latex: "\\lim_{x \\to a} f(x)", category: "Calculus" },
  { label: "Limit at infinity", latex: "\\lim_{x \\to \\infty} \\frac{1}{x} = 0", category: "Calculus" },
  { label: "Derivative", latex: "\\frac{df}{dx}", category: "Calculus" },
  { label: "Second derivative", latex: "\\frac{d^2f}{dx^2}", category: "Calculus" },
  { label: "Partial derivative", latex: "\\frac{\\partial f}{\\partial x}", category: "Calculus" },
  { label: "Chain rule", latex: "\\frac{dy}{dx} = \\frac{dy}{du} \\cdot \\frac{du}{dx}", category: "Calculus" },
  { label: "Indefinite integral", latex: "\\int f(x)\\,dx", category: "Calculus" },
  { label: "Definite integral", latex: "\\int_{a}^{b} f(x)\\,dx", category: "Calculus" },
  { label: "Double integral", latex: "\\iint_D f(x,y)\\,dA", category: "Calculus" },

  { label: "Summation", latex: "\\sum_{i=1}^{n} a_i", category: "Summation" },
  { label: "Product", latex: "\\prod_{i=1}^{n} a_i", category: "Summation" },
  { label: "Geometric series", latex: "\\sum_{k=0}^{\\infty} ar^k = \\frac{a}{1-r}", category: "Summation" },

  { label: "2x2 Matrix", latex: "\\begin{pmatrix} a & b \\\\ c & d \\end{pmatrix}", category: "Matrices" },
  { label: "3x3 Matrix", latex: "\\begin{pmatrix} a & b & c \\\\ d & e & f \\\\ g & h & i \\end{pmatrix}", category: "Matrices" },
  { label: "Determinant", latex: "\\begin{vmatrix} a & b \\\\ c & d \\end{vmatrix} = ad - bc", category: "Matrices" },

  { label: "Alpha, Beta, Gamma", latex: "\\alpha, \\beta, \\gamma", category: "Greek Letters" },
  { label: "Pi", latex: "\\pi \\approx 3.14159", category: "Greek Letters" },
  { label: "Sigma, Delta", latex: "\\Sigma, \\Delta, \\Omega", category: "Greek Letters" },

  { label: "Angle", latex: "\\angle ABC = 90°", category: "Geometry" },
  { label: "Triangle area", latex: "A = \\frac{1}{2}bh", category: "Geometry" },
  { label: "Circle area", latex: "A = \\pi r^2", category: "Geometry" },
  { label: "Pythagorean theorem", latex: "a^2 + b^2 = c^2", category: "Geometry" },
];


// Put the Excalidraw sidepanel in whichever window the drawing is in.
//
// The plugin's getOrCreate() takes getLeavesOfType(...)[0] regardless of window and
// otherwise falls back to getRightLeaf(), which only exists in the main window. With
// a drawing popped out to another monitor the panel therefore lands on the wrong
// screen. Window identity comes from the leaf's container, exactly as the plugin's
// own getContainerForDocument does.
//
// This is a no-op whenever a panel already sits in the right window, so repeated
// script runs never churn the layout or disturb other plugins' tabs.
const SIDEPANEL_TYPE = "excalidraw-sidepanel";

function containerOf(leaf) {
  try { return leaf?.getContainer?.() ?? null; } catch { return null; }
}

function drawingLeaf() {
  const ws = ea.plugin.app.workspace;
  const leaves = ws.getLeavesOfType("excalidraw");
  if (!leaves.length) return null;
  // Prefer the drawing actually being worked in.
  const lastId = ea.plugin.lastActiveExcalidrawLeafID;
  const last = lastId ? leaves.find((l) => l.id === lastId) : null;
  return last ?? leaves.find((l) => l === ws.activeLeaf) ?? leaves[0];
}

async function ensureSidepanelNearDrawing() {
  try {
    const ws = ea.plugin.app.workspace;
    const drawing = drawingLeaf();
    if (!drawing) return;                       // nothing open — leave the layout alone
    const target = containerOf(drawing);
    if (!target) return;

    const panels = ws.getLeavesOfType(SIDEPANEL_TYPE);
    // Common case: already in the right window. Do nothing at all.
    if (panels.some((p) => containerOf(p) === target)) return;

    // Any surviving panel in another window would win getLeavesOfType()[0].
    for (const p of panels) p.detach();

    // The main window has real sidebars, so let the plugin use getRightLeaf there.
    if (target === ws.rootSplit) return;

    // Popout windows have no sidebars: place the panel beside the drawing instead.
    const leaf = ws.createLeafBySplit(drawing);
    await leaf.setViewState({ type: SIDEPANEL_TYPE, active: true });
  } catch (err) {
    console.error("ExcaliMath: could not place the sidepanel", err);
  }
}

// A sidepanel tab restored at startup is executed as executeScript(void 0, …) — with
// no view — so ea.targetView is undefined and every canvas call silently no-ops.
// Rebind to whichever drawing is live before each action that touches the canvas.
function useDrawing() {
  const ws = ea.plugin.app.workspace;
  const view = ea.targetView
    ?? ea.plugin.activeExcalidrawView
    ?? ws.getLeavesOfType("excalidraw").map((l) => l.view).find(Boolean)
    ?? null;
  if (view && ea.targetView !== view) {
    try { ea.setView(view); } catch { ea.targetView = view; }
  }
  return view ?? null;
}

await ensureSidepanelNearDrawing();

// At most one sidepanel tab may exist per script — reuse rather than stacking duplicates.
// Omitting the name lets the plugin resolve it from ea.activeScript.
const existing = ea.checkForActiveSidepanelTabForScript
  ? ea.checkForActiveSidepanelTabForScript()
  : null;
if (existing) {
  ea.toggleSidepanelView?.();
  return;
}

const tab = await ea.createSidepanelTab(SCRIPT_NAME, true, true);
if (!tab) {
  new Notice("ExcaliMath: could not open the sidepanel tab.");
  return;
}

// Obsidian's own MathJax powers the preview — no bundled KaTeX needed.
let obsidian = null;
try {
  obsidian = require("obsidian");
} catch (e) {
  // Preview degrades to plain source text; insertion still works.
}

const root = tab.contentEl;
while (root.firstChild) root.removeChild(root.firstChild);

// Obsidian CSS variables keep the panel in step with the active theme automatically.
const style = document.createElement("style");
style.textContent = `
.exm-wrap { display:flex; flex-direction:column; gap:10px; padding:10px; height:100%; box-sizing:border-box; }
.exm-label { font-size:12px; font-weight:600; color:var(--text-muted); text-transform:uppercase; letter-spacing:.04em; }
.exm-input { width:100%; min-height:80px; resize:vertical; font-family:var(--font-monospace); font-size:13px;
  background:var(--background-primary-alt); color:var(--text-normal);
  border:1px solid var(--background-modifier-border); border-radius:6px; padding:8px; box-sizing:border-box; }
.exm-preview { min-height:64px; display:flex; align-items:center; justify-content:center; overflow-x:auto;
  background:var(--background-primary-alt); border:1px solid var(--background-modifier-border);
  border-radius:6px; padding:10px; color:var(--text-normal); }
.exm-preview.exm-error { color:var(--text-error); font-size:12px; font-family:var(--font-monospace); justify-content:flex-start; }
.exm-row { display:flex; gap:8px; }
.exm-row button { flex:1; }
.exm-search { width:100%; box-sizing:border-box; }
.exm-lib { flex:1; overflow-y:auto; border:1px solid var(--background-modifier-border); border-radius:6px; }
.exm-cat { font-size:11px; font-weight:700; color:var(--text-muted); padding:6px 8px 2px; text-transform:uppercase; }
.exm-item { padding:5px 10px; font-size:13px; cursor:pointer; border-radius:4px; margin:0 4px; color:var(--text-normal); }
.exm-item:hover { background:var(--background-modifier-hover); }
.exm-status { font-size:11px; color:var(--text-muted); min-height:14px; }
`;
root.appendChild(style);

const wrap = document.createElement("div");
wrap.className = "exm-wrap";
root.appendChild(wrap);

function el(tag, cls, parent, text) {
  const n = document.createElement(tag);
  if (cls) n.className = cls;
  if (text !== undefined) n.textContent = text;
  (parent || wrap).appendChild(n);
  return n;
}

el("div", "exm-label", wrap, "LaTeX");
const input = el("textarea", "exm-input", wrap);
input.placeholder = "e.g. \\frac{-b \\pm \\sqrt{b^2 - 4ac}}{2a}";
input.spellcheck = false;

el("div", "exm-label", wrap, "Preview");
const preview = el("div", "exm-preview", wrap);

const btnRow = el("div", "exm-row", wrap);
const insertBtn = el("button", null, btnRow, "Insert");
insertBtn.classList.add("mod-cta");
const loadBtn = el("button", null, btnRow, "Load selection");

const status = el("div", "exm-status", wrap);

el("div", "exm-label", wrap, "Expression library");
const search = el("input", "exm-search", wrap);
search.type = "text";
search.placeholder = "Filter expressions…";
const lib = el("div", "exm-lib", wrap);

// ── Preview ──

let previewToken = 0;
async function updatePreview() {
  const tex = input.value.trim();
  const token = ++previewToken;
  preview.classList.remove("exm-error");
  while (preview.firstChild) preview.removeChild(preview.firstChild);

  if (!tex) {
    preview.textContent = "";
    return;
  }
  try {
    // Automate scripts do not always have Obsidian's plugin-scoped require().
    // Use the same renderer as canvas insertion when that module is unavailable.
    if (!obsidian?.renderMath) {
      const colour = document.body.classList.contains("theme-dark") ? "#cdd6f4" : "#1e1e1e";
      const rendered = await ea.tex2dataURL(`\\color{${colour}}{${tex}}`, 2);
      if (token !== previewToken) return;
      if (!rendered?.dataURL) throw new Error("Enable Excalidraw Extras and its MathJax to SVG feature.");
      const image = document.createElement("img");
      image.src = rendered.dataURL;
      image.alt = tex;
      image.style.maxWidth = "100%";
      preview.appendChild(image);
      return;
    }
    if (obsidian.loadMathJax) await obsidian.loadMathJax();
    if (token !== previewToken) return; // a newer keystroke won
    const rendered = obsidian.renderMath(tex, true);
    preview.appendChild(rendered);
    obsidian.finishRenderMath?.();
  } catch (err) {
    preview.classList.add("exm-error");
    preview.textContent = String(err?.message ?? err);
  }
}

let debounce = null;
input.addEventListener("input", () => {
  window.clearTimeout(debounce);
  debounce = window.setTimeout(updatePreview, 150);
});

// ── Library ──

function renderLibrary(filter) {
  while (lib.firstChild) lib.removeChild(lib.firstChild);
  const needle = (filter || "").toLowerCase();
  let lastCategory = null;

  for (const entry of EXPRESSIONS) {
    if (needle && !entry.label.toLowerCase().includes(needle) && !entry.latex.toLowerCase().includes(needle)) {
      continue;
    }
    if (entry.category !== lastCategory) {
      el("div", "exm-cat", lib, entry.category);
      lastCategory = entry.category;
    }
    const item = el("div", "exm-item", lib, entry.label);
    item.title = entry.latex;
    item.addEventListener("click", () => {
      input.value = entry.latex;
      input.focus();
      updatePreview();
    });
  }
  if (!lib.firstChild) el("div", "exm-cat", lib, "No matches");
}

search.addEventListener("input", () => renderLibrary(search.value));
renderLibrary("");


/**
 * Refuse to run if LaTeX cannot actually be rendered.
 *
 * tex2dataURL() fetches MathJax through the plugin's extras gateway and simply
 * returns null when it is unavailable — no error, no image. addLaTex then creates
 * an element with nothing in it, which looks exactly like success. With
 * "replace ink" on, the strokes were deleted and nothing took their place.
 * Checking first turns silent data loss into a message.
 */
async function ensureLatexRenderer() {
  // Probe the real render path rather than inspecting the gateway: MathJax lives in
  // the Excalidraw Extras plugin and can be missing for several unrelated reasons
  // (plugin not installed, not enabled, its "MathJax to SVG" feature switched off,
  // an activation prompt dismissed). tex2dataURL answers null for all of them, so
  // rendering one trivial glyph is the only trustworthy check. MathJax is cached
  // after the first call, so this costs nothing on later runs.
  const reasons = [];
  const original = console.error;
  console.error = (...args) => {
    try {
      if (/MathJax/i.test(String(args[0] ?? ""))) {
        reasons.push(args.slice(1).map((a) => a?.message ?? String(a)).join(" "));
      }
    } catch { /* never let logging break the probe */ }
    original.apply(console, args);
  };
  let probe = null;
  try { probe = await ea.tex2dataURL("x", 1); }
  catch (err) { reasons.push(err?.message ?? String(err)); }
  finally { console.error = original; }
  if (probe) return;

  const why = reasons.filter(Boolean).join("; ");
  throw new Error(
    "LaTeX cannot be rendered: MathJax returned nothing." +
    (why ? " Reason: " + why + "." : "") +
    ' Enable the "Excalidraw Extras" community plugin (Settings \u2192 Community plugins) and ' +
    'check that its "MathJax to SVG" feature is on. Nothing was changed.');
}

// ── Theme tint ──
// A new equation takes the tint the math pen uses for this canvas (Math Pen panel
// settings), so it stays legible on Catppuccin Mocha. A \color you type yourself wins.
const SETTINGS_PATH = "Excalidraw/Scripts/lib/mathpen-settings.json";
const TINT_MOCHA_FALLBACK = "#cdd6f4";  // Catppuccin Mocha "Text"
const CATPPUCCIN_MOCHA_BG = new Set(["#1e1e2e", "#181825", "#11111b"]);

function normalizeHex(hex) {
  let h = String(hex ?? "").trim().toLowerCase();
  if (/^#[0-9a-f]{3}$/.test(h)) h = "#" + [...h.slice(1)].map((c) => c + c).join("");
  return h;
}

function relativeLuminance(hex) {
  const h = normalizeHex(hex);
  if (!/^#[0-9a-f]{6}$/.test(h)) return 1;
  const [r, g, b] = [1, 3, 5].map((i) => parseInt(h.slice(i, i + 2), 16) / 255);
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
}

async function themed(tex, view) {
  if (/^\s*\\color\b/.test(tex)) return tex;
  let saved = {};
  try {
    const adapter = ea.plugin.app.vault.adapter;
    if (await adapter.exists(SETTINGS_PATH)) saved = JSON.parse(await adapter.read(SETTINGS_PATH));
  } catch (err) {
    console.error("ExcaliMath: could not read math pen settings", err);
  }
  const s = { tint: null, tintMocha: TINT_MOCHA_FALLBACK, ...saved };
  let dark = false;
  try {
    const bg = normalizeHex(view.excalidrawAPI.getAppState().viewBackgroundColor);
    dark = CATPPUCCIN_MOCHA_BG.has(bg) || relativeLuminance(bg) < 0.35;
  } catch { /* no canvas state: treat it as light */ }
  const tint = dark ? (s.tintMocha || s.tint || TINT_MOCHA_FALLBACK) : s.tint;
  return tint ? `\\color{${tint}} ${tex}` : tex;
}

// ── Canvas interaction ──

// The drawing's equation table is what the plugin actually renders from, so read it
// first. customData.latex — stamped by addLaTex and the plugin's own LaTeX editor —
// travels with the element and covers an element the table does not know.
function latexOf(element, view) {
  if (!element || element.type !== "image") return null;
  if (element.fileId) {
    const equation = view?.excalidrawData?.getEquation?.(element.fileId);
    if (equation?.latex?.trim()) return equation.latex;
  }
  const fromCustomData = element.customData?.latex;
  return typeof fromCustomData === "string" && fromCustomData.trim() ? fromCustomData : null;
}

function getSelectedEquation() {
  const view = useDrawing();
  if (!view) return null;
  const selected = ea.getViewSelectedElements();
  if (selected.length !== 1) return null;
  const latex = latexOf(selected[0], view);
  return latex ? { element: selected[0], latex } : null;
}

let editing = null;

function setEditing(target) {
  editing = target;
  insertBtn.textContent = target ? "Update equation" : "Insert";
  status.textContent = target ? "Editing the selected equation." : "";
}

loadBtn.addEventListener("click", () => {
  if (!useDrawing()) { status.textContent = "Open an Excalidraw drawing first."; return; }
  const selected = ea.getViewSelectedElements();
  const target = getSelectedEquation();
  if (!target) {
    status.textContent = selected.length === 1
      ? "That element is not a LaTeX equation this panel can read."
      : selected.length
        ? `Select exactly one equation — ${selected.length} elements are selected.`
        : "Select an equation on the canvas first.";
    return;
  }
  input.value = target.latex;
  setEditing(target);
  updatePreview();
});

insertBtn.addEventListener("click", async () => {
  const view = useDrawing();
  if (!view) { status.textContent = "Open an Excalidraw drawing first."; return; }
  try { await ensureLatexRenderer(); }
  catch (err) { status.textContent = String(err?.message ?? err); return; }
  const tex = input.value.trim();
  if (!tex) {
    status.textContent = "Nothing to insert — the LaTeX box is empty.";
    return;
  }
  // addLaTex stamps this source into customData.latex, just as the plugin's own
  // editor does, so the element carries what it renders.
  const source = await themed(tex, view);
  try {
    ea.clear();
    if (editing) {
      // Replace in place so the equation keeps its position on the canvas. Render
      // first: a typo must not cost the equation that is already there.
      const { x, y } = editing.element;
      if (!(await ea.addLaTex(x, y, source))) {
        status.textContent = "MathJax could not render that — the equation was left as it was.";
        return;
      }
      ea.deleteViewElements([editing.element]);
      await ea.addElementsToView(false, true);
      status.textContent = "Equation updated.";
      setEditing(null);
    } else {
      const centre = ea.getViewCenterPosition();
      if (!(await ea.addLaTex(centre.x, centre.y, source))) {
        status.textContent = "MathJax could not render that — nothing was inserted.";
        return;
      }
      await ea.addElementsToView(false, true);
      status.textContent = "Equation inserted.";
    }
  } catch (err) {
    status.textContent = `Failed: ${err?.message ?? err}`;
  }
});

// Re-check the selection whenever the user comes back to the tab.
tab.onFocus?.(() => {
  if (!editing) return;
  if (!getSelectedEquation()) setEditing(null);
});

input.focus();
