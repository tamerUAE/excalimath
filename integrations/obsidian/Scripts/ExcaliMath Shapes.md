/*
ExcaliMath — Shape browser.

Opens a persistent sidepanel tab that browses the STEM shape packs in
Excalidraw/Libraries — geometry, algebra, statistics,
physics/circuits, biology and chemistry. Search across every pack, then click
a shape to drop it at the centre of the view.

Thumbnails render lazily as you scroll and follow the current light/dark theme.
Drop any additional .excalidrawlib file into the folder and it is picked up
automatically.

Shape packs from https://github.com/tamerUAE/excalimath (scripts/output).
```js*/

const SCRIPT_NAME = "ExcaliMath Shapes";
const LIBRARY_DIR = "Excalidraw/Libraries";
const THUMB_PADDING = 5;

const app = ea.plugin.app;

// ══ Library loading ══

function prettyPackName(path) {
  const base = path.split("/").pop().replace(/\.excalidrawlib$/i, "");
  return base
    .split(/[-_]/)
    .map((w) => w.charAt(0).toUpperCase() + w.slice(1))
    .join(" ");
}

async function loadPacks() {
  if (!(await app.vault.adapter.exists(LIBRARY_DIR))) {
    throw new Error(`No library folder at ${LIBRARY_DIR}`);
  }
  const listing = await app.vault.adapter.list(LIBRARY_DIR);
  const files = (listing.files || []).filter((f) => f.toLowerCase().endsWith(".excalidrawlib")).sort();
  if (!files.length) throw new Error(`No .excalidrawlib files in ${LIBRARY_DIR}`);

  const packs = [];
  for (const file of files) {
    try {
      const parsed = JSON.parse(await app.vault.adapter.read(file));
      // v2 uses libraryItems; v1 used library.
      const rawItems = parsed.libraryItems || parsed.library || [];
      const items = rawItems
        .map((item, idx) => {
          const elements = item.elements || item;
          return {
            id: item.id || `${file}#${idx}`,
            name: deriveItemName(item, elements, idx),
            elements,
          };
        })
        .filter((item) => Array.isArray(item.elements) && item.elements.length);
      if (items.length) packs.push({ name: prettyPackName(file), file, items });
    } catch (err) {
      console.error(`ExcaliMath Shapes: could not read ${file}`, err);
    }
  }
  return packs;
}

/**
 * Work out a usable label for a library item.
 *
 * v2 libraries carry a name. v1 ones are bare arrays of elements with no metadata
 * at all, so every item would otherwise browse and search as "Item 7". Many of
 * them label themselves with a text element; where they do not, describing the
 * shapes is still far more useful than an index.
 */
function deriveItemName(item, elements, idx) {
  const given = typeof item?.name === "string" ? item.name.trim() : "";
  if (given) return given;

  const label = (elements || []).find(
    (e) => e.type === "text" && String(e.text || "").trim());
  if (label) return String(label.text).trim().replace(/\s+/g, " ").slice(0, 48);

  const counts = {};
  for (const e of elements || []) if (e.type) counts[e.type] = (counts[e.type] || 0) + 1;
  const parts = Object.entries(counts)
    .sort((a, b) => b[1] - a[1])
    .slice(0, 2)
    .map(([type, n]) => (n > 1 ? `${n}× ${type}` : type));
  return parts.length ? `${parts.join(" + ")} ${idx + 1}` : `Item ${idx + 1}`;
}

// ══ Element cloning ══

// Library items carry fixed ids. Inserting the same shape twice would collide,
// so every insert gets fresh ids with all cross-references remapped to match.
function newId() {
  const alphabet = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
  let out = "";
  const rnd = new Uint8Array(21);
  crypto.getRandomValues(rnd);
  for (const b of rnd) out += alphabet[b % alphabet.length];
  return out;
}

/**
 * Fill in text-element fields the shape packs omit.
 *
 * Every text element in these libraries ships without rawText or lineHeight. The
 * plugin runs matchAll over rawText to pull out links and tags while saving, so a
 * missing value throws "Cannot read properties of undefined (reading 'matchAll')"
 * the moment an inserted shape is written to the file.
 */
function normaliseTextElement(el) {
  if (el.type !== "text") return el;
  if (el.rawText === undefined || el.rawText === null) {
    el.rawText = el.originalText ?? el.text ?? "";
  }
  if (el.originalText === undefined || el.originalText === null) {
    el.originalText = el.text ?? "";
  }
  if (el.lineHeight === undefined || el.lineHeight === null) el.lineHeight = 1.25;
  if (el.textAlign === undefined) el.textAlign = "left";
  if (el.verticalAlign === undefined) el.verticalAlign = "top";
  return el;
}

function cloneWithNewIds(elements) {
  const clones = JSON.parse(JSON.stringify(elements)).map(normaliseTextElement);
  const idMap = new Map();
  const groupMap = new Map();

  for (const el of clones) {
    idMap.set(el.id, newId());
    for (const g of el.groupIds || []) if (!groupMap.has(g)) groupMap.set(g, newId());
  }
  const remap = (id) => idMap.get(id) ?? id;

  for (const el of clones) {
    el.id = idMap.get(el.id);
    if (el.groupIds) el.groupIds = el.groupIds.map((g) => groupMap.get(g) ?? g);
    if (Array.isArray(el.boundElements)) {
      el.boundElements = el.boundElements.map((b) => (b && b.id ? { ...b, id: remap(b.id) } : b));
    }
    if (el.startBinding?.elementId) el.startBinding = { ...el.startBinding, elementId: remap(el.startBinding.elementId) };
    if (el.endBinding?.elementId) el.endBinding = { ...el.endBinding, elementId: remap(el.endBinding.elementId) };
    if (el.containerId) el.containerId = remap(el.containerId);
    if (el.frameId) el.frameId = remap(el.frameId);
  }
  return clones;
}

// ══ Theme ══

function isDarkTheme() {
  try { return ea.getExcalidrawAPI()?.getAppState()?.theme === "dark"; }
  catch { return document.body.classList.contains("theme-dark"); }
}

// ══ Shared ea access ══

// Thumbnail rendering and insertion both drive ea.elementsDict, so serialise
// them to stop one clobbering the other mid-flight.
let queue = Promise.resolve();
function exclusive(task) {
  const run = queue.then(task, task);
  queue = run.catch(() => {});
  return run;
}

async function renderThumb(item, dark) {
  return exclusive(async () => {
    ea.clear();
    ea.copyViewElementsToEAforEditing(cloneWithNewIds(item.elements));
    let exportSettings;
    try { exportSettings = ea.getExportSettings?.(false, false); } catch { exportSettings = undefined; }
    const svg = await ea.createSVG(undefined, false, exportSettings, undefined, dark ? "dark" : "light", THUMB_PADDING);
    ea.clear();
    return svg;
  });
}

async function insertItem(item) {
  return exclusive(async () => {
    if (!useDrawing()) throw new Error("open an Excalidraw drawing first");
    ea.clear();
    ea.copyViewElementsToEAforEditing(cloneWithNewIds(item.elements));
    const els = ea.getElements();
    if (!els.length) throw new Error("That shape has no elements");
    // Library coordinates are arbitrary — centre the shape in the current view.
    const bb = ea.getBoundingBox(els);
    const c = ea.getViewCenterPosition();
    const dx = c.x - (bb.topX + bb.width / 2);
    const dy = c.y - (bb.topY + bb.height / 2);
    for (const el of els) { el.x += dx; el.y += dy; }
    await ea.addElementsToView(false, true);
    ea.clear();
  });
}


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

// ══ Panel ══
const existing = ea.checkForActiveSidepanelTabForScript
  ? ea.checkForActiveSidepanelTabForScript()
  : null;
if (existing) { ea.toggleSidepanelView?.(); return; }

const tab = await ea.createSidepanelTab(SCRIPT_NAME, true, true);
if (!tab) { new Notice("ExcaliMath: could not open the sidepanel tab."); return; }

const root = tab.contentEl;
while (root.firstChild) root.removeChild(root.firstChild);

const style = document.createElement("style");
style.textContent = `
.exs-wrap { display:flex; flex-direction:column; gap:8px; padding:10px; height:100%; box-sizing:border-box; }
.exs-search { width:100%; box-sizing:border-box; }
.exs-scroll { flex:1; overflow-y:auto; }
.exs-pack { margin-bottom:6px; }
.exs-head { display:flex; align-items:center; gap:6px; cursor:pointer; padding:5px 4px;
  font-size:12px; font-weight:700; color:var(--text-muted); text-transform:uppercase; letter-spacing:.03em; }
.exs-head:hover { color:var(--text-normal); }
.exs-caret { transition:transform .12s ease; display:inline-block; }
.exs-caret.exs-open { transform:rotate(90deg); }
.exs-count { margin-left:auto; font-weight:500; text-transform:none; letter-spacing:0; }
.exs-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(84px,1fr)); gap:6px; padding:2px; }
.exs-tile { display:flex; flex-direction:column; align-items:center; gap:4px; padding:6px 4px; cursor:pointer;
  border:1px solid var(--background-modifier-border); border-radius:6px; background:var(--background-primary-alt); }
.exs-tile:hover { border-color:var(--interactive-accent); }
.exs-thumb { height:56px; width:100%; display:flex; align-items:center; justify-content:center; overflow:hidden; }
.exs-thumb svg { max-width:100%; max-height:56px; width:auto; height:auto; }
.exs-name { font-size:10px; line-height:1.2; text-align:center; color:var(--text-normal); word-break:break-word; }
.exs-status { font-size:11px; color:var(--text-muted); min-height:14px; }
`;
root.appendChild(style);

const wrap = document.createElement("div");
wrap.className = "exs-wrap";
root.appendChild(wrap);

function el(tag, cls, parent, text) {
  const n = document.createElement(tag);
  if (cls) n.className = cls;
  if (text !== undefined) n.textContent = text;
  (parent || wrap).appendChild(n);
  return n;
}

const search = el("input", "exs-search", wrap);
search.type = "text";
search.placeholder = "Search all shapes…";
const scroll = el("div", "exs-scroll", wrap);
const status = el("div", "exs-status", wrap);

let packs = [];
let dark = isDarkTheme();
const thumbCache = new Map();   // item.id -> SVG outerHTML for the current theme
const openPacks = new Set();

// Render thumbnails only as tiles scroll into view — 69 eager renders is slow.
const observer = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    if (!entry.isIntersecting) continue;
    observer.unobserve(entry.target);
    void fillThumb(entry.target);
  }
}, { root: scroll, rootMargin: "80px" });

async function fillThumb(tile) {
  const item = tile._item;
  if (!item) return;
  const host = tile.querySelector(".exs-thumb");
  const cached = thumbCache.get(item.id);
  if (cached) { host.innerHTML = cached; return; }
  try {
    const svg = await renderThumb(item, dark);
    const markup = svg?.outerHTML ?? "";
    thumbCache.set(item.id, markup);
    host.innerHTML = markup;
  } catch (err) {
    host.textContent = "?";
    console.error(`ExcaliMath Shapes: thumbnail failed for ${item.name}`, err);
  }
}

function renderList() {
  observer.disconnect();
  while (scroll.firstChild) scroll.removeChild(scroll.firstChild);
  const needle = search.value.trim().toLowerCase();
  let shown = 0;

  for (const pack of packs) {
    const matches = needle
      ? pack.items.filter((i) => i.name.toLowerCase().includes(needle))
      : pack.items;
    if (!matches.length) continue;
    shown += matches.length;

    // A search auto-expands so results are visible without extra clicks.
    const open = needle ? true : openPacks.has(pack.name);
    const section = el("div", "exs-pack", scroll);
    const head = el("div", "exs-head", section);
    const caret = el("span", "exs-caret" + (open ? " exs-open" : ""), head, "▶");
    el("span", null, head, pack.name);
    el("span", "exs-count", head, String(matches.length));

    head.addEventListener("click", () => {
      if (openPacks.has(pack.name)) openPacks.delete(pack.name);
      else openPacks.add(pack.name);
      renderList();
    });
    if (!open) continue;
    caret.classList.add("exs-open");

    const grid = el("div", "exs-grid", section);
    for (const item of matches) {
      const tile = el("div", "exs-tile", grid);
      tile._item = item;
      tile.title = `${item.name} — click to insert`;
      el("div", "exs-thumb", tile);
      el("div", "exs-name", tile, item.name);
      tile.addEventListener("click", async () => {
        status.textContent = `Inserting ${item.name}…`;
        try {
          await insertItem(item);
          status.textContent = `Inserted ${item.name}.`;
        } catch (err) {
          console.error(`ExcaliMath Shapes: inserting "${item.name}" failed`, err);
          status.textContent = `Failed: ${err?.message ?? err}`;
        }
      });
      observer.observe(tile);
    }
  }

  if (!shown) status.textContent = needle ? "No shapes match that search." : "No shapes found.";
  else if (needle) status.textContent = `${shown} match${shown === 1 ? "" : "es"}.`;
  else status.textContent = "";
}

search.addEventListener("input", renderList);

// Thumbnails bake in the theme's stroke colour, so drop the cache on a change.
const previousHook = ea.onCanvasColorChangeHook;
ea.onCanvasColorChangeHook = (eaRef, view, color) => {
  try { previousHook?.(eaRef, view, color); } catch { /* not ours to fix */ }
  const nowDark = isDarkTheme();
  if (nowDark !== dark) { dark = nowDark; thumbCache.clear(); renderList(); }
};

try {
  status.textContent = "Loading shape packs…";
  packs = await loadPacks();
  const total = packs.reduce((n, p) => n + p.items.length, 0);
  if (packs.length) openPacks.add(packs[0].name);
  renderList();
  status.textContent = `${total} shapes in ${packs.length} pack${packs.length === 1 ? "" : "s"}.`;
} catch (err) {
  status.textContent = String(err?.message ?? err);
}
