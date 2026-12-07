/*
ExcaliMath — Canvas Tools.

Open a toolbox beside an existing drawing. Math tools work independently of
Claude Canvas. The optional review buttons call Claude Canvas only when clicked.
```js*/
const name = "ExcaliMath Canvas Tools";
const app = ea.plugin.app;
const workspace = app.workspace;
const folder = (ea.plugin.settings.scriptFolderPath || "Excalidraw/Scripts").replace(/\/+$/, "");

if (typeof ea.createSidepanelTab !== "function") {
  new Notice("Update Obsidian Excalidraw to use the Canvas Tools sidepane.");
  return;
}
const tab = await ea.createSidepanelTab(name, false, true);
if (!tab?.contentEl) return;

const root = tab.contentEl;
root.replaceChildren();
const doc = root.ownerDocument;
function add(tag, parent, text) {
  const element = doc.createElement(tag);
  element.textContent = text;
  parent.appendChild(element);
  return element;
}

add("h3", root, "ExcaliMath Canvas Tools");
function drawing() {
  const leaves = workspace.getLeavesOfType("excalidraw").filter(leaf =>
    leaf.containerEl?.ownerDocument === doc && leaf.view?.excalidrawAPI);
  return leaves.find(leaf => leaf === workspace.activeLeaf)?.view
    ?? leaves.find(leaf => leaf.id === ea.plugin.lastActiveExcalidrawLeafID)?.view
    ?? leaves.find(leaf => leaf.view === ea.targetView)?.view
    ?? (leaves.length === 1 ? leaves[0].view : null);
}

function action(group, title, description, run) {
  const row = add("div", group, "");
  row.style.marginBlockEnd = "0.85em";
  const button = add("button", row, title);
  button.type = "button";
  add("div", row, description).classList.add("setting-item-description");
  button.addEventListener("click", async () => {
    const view = drawing();
    if (!view) {
      new Notice("Select an Excalidraw drawing in this window first.");
      return;
    }
    button.disabled = true;
    try { await run(view); }
    catch (error) { new Notice(`ExcaliMath: ${error?.message ?? error}`); }
    finally { button.disabled = false; }
  });
  return button;
}

const math = add("section", root, "");
add("h4", math, "Math and diagrams");
for (const [title, description, script] of [
  ["Equation", "Preview, insert or edit LaTeX.", "ExcaliMath Equation"],
  ["Graph", "Plot functions or data.", "ExcaliMath Graph"],
  ["Shapes", "Browse the STEM libraries.", "ExcaliMath Shapes"],
  ["Math Pen", "Configure handwriting conversion.", "ExcaliMath Math Pen"],
]) {
  const file = app.vault.getAbstractFileByPath(`${folder}/${script}.md`);
  if (!file || file.extension !== "md") continue;
  action(math, title, description, view =>
    ea.plugin.scriptEngine.executeScriptFile(view, file, script));
}

const review = add("section", root, "");
add("h4", review, "Drawing review");
const bridgeId = "claude-bridge";
const bridge = app.plugins.plugins[bridgeId];
const reviewTools = [
  ["Live Check", "Check the visible work and highlight possible mistakes.", "liveCheck"],
  ["Good Question", "Suggest questions about the visible work and its parent note.", "goodQuestion"],
];
for (const [title, description, method] of reviewTools) {
  const button = action(review, title, description, view => {
    const current = app.plugins.plugins[bridgeId];
    if (typeof current?.[method] !== "function") {
      throw new Error("Enable the Claude Canvas plugin to use drawing review.");
    }
    return current[method](view);
  });
  button.disabled = typeof bridge?.[method] !== "function";
}
add("p", review, "Review requires the optional Claude Canvas plugin. Clicking a review button sends drawing context to your configured bridge.")
  .classList.add("setting-item-description");
