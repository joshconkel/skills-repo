# Interactive HTML Output

Output format for this skill: a single self-contained HTML file (not a bare Mermaid code block) so reviewers can click any node and see the security-relevant detail behind it — file/line evidence, trust zone, classification, and STRIDE notes for boundary crossings. This follows the same interactive-diagram pattern as the `flow-diagram` Claude Code skill (wrode/flow-diagram), adapted so the detail panel carries threat-modeling fields instead of generic code-trace fields.

## A note on network access

The template below loads Mermaid.js from a public CDN (`cdn.jsdelivr.net`) at render time — this is the one external dependency anywhere in this skill. It works fine in environments where whatever renders the HTML (a browser, a canvas preview) has outbound internet access. It will **not** work in an environment with no external internet access, since the import will simply fail to load and the diagram area will render blank while the rest of the page (legend, click panel shell) still appears.

If you know the rendering environment has no internet access (check with the user if unsure — some sandboxes, including some enterprise agent platforms, run fully offline):

- **Prefer the portable Mermaid artifact** (`references/mermaid-artifact-output.md`) as the primary deliverable in this case — it has no CDN dependency at all, since GitHub, GitLab, and VS Code all render Mermaid natively without fetching anything from the viewer's browser.
- Still produce the interactive HTML, but say plainly that its diagram area may not render in an offline preview and that it's meant to be opened in a normal, internet-connected browser instead.
- If the user's organization has an internally-hosted mirror of the Mermaid bundle (common in security-conscious enterprises that mirror public CDN assets), swap the import URL for that internal one instead of jsdelivr.

## Node metadata

For every node in the diagram, prepare a JSON object keyed by node ID:

- `id`: unique node ID used in Mermaid (must match exactly, including case)
- `label`: display name
- `file`: relative file path (or manifest path, e.g. `kubernetes-manifests/checkoutservice.yaml`) that is evidence for this node's existence
- `line`: line number of the key evidence (import, route decorator, env var, SDK call)
- `role`: one of `external_entity`, `process`, `data_store` (drives shape, per `legend.md`) — for `data_store` nodes, apply **both** `class NodeId store;` (for the open-ended rectangle CSS override) **and** the usual layer classDef (`class NodeId database;`) in the Mermaid source, since these are independent CSS classes stacked on the same node
- `layer`: one of `api`, `service`, `database`, `async` (drives color, per `legend.md`)
- `trustZone`: name of the subgraph/zone this node sits in
- `description`: what this node does (1-2 sentences)
- `code`: the 2-5 key lines of code/config that are the evidence (not the whole file)

For every **edge** that crosses a trust boundary (per `trust-boundaries.md`), also prepare an edge metadata object:

- `id`: unique edge ID (e.g. `e_shopassist_gemini`)
- `from` / `to`: node IDs
- `dataClassification`: the tag(s) from `legend.md`, e.g. `["SECRET", "CODE"]`
- `checksTriggered`: which of the five trust-boundary checks fired, e.g. `["network", "ownership"]`
- `strideNotes`: brief per-category notes per `stride-notes.md`, only for the categories actually relevant to this edge — don't force all six
- `reviewerNote`: one sentence a human reviewer should verify or act on for this specific edge

This metadata powers the click-to-inspect detail panel — it's the mechanism that lets a reviewer scan the diagram visually (color + shape + thick edges) and then drill into exactly the evidence and questions behind any specific node or crossing, without leaving the diagram.

## HTML template

Fill in `{title}`, `{description}`, `{mermaid_content}`, and `{node_data_json}` (a JSON object of all node **and** edge metadata, keyed by ID). Write the result to a file named `dfd-<name>.html` in whatever output/working location your environment provides for deliverables (e.g. `/mnt/user-data/outputs/` in Claude's file-creation environment; the equivalent working directory or attachment mechanism elsewhere), then make it available to the user.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Threat Model: {title}</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { background: #111; color: #ccc; font-family: 'SF Mono', 'Cascadia Code', 'Fira Code', monospace; }

  .layout { display: grid; grid-template-columns: 1fr 380px; height: 100vh; }
  .layout.panel-closed { grid-template-columns: 1fr 0; }

  .diagram-side { overflow: hidden; display: flex; flex-direction: column; }
  .header { padding: 16px 20px 0; }
  .header h1 { font-size: 16px; font-weight: 500; color: #eee; }
  .header p { font-size: 11px; color: #555; margin-top: 2px; }

  .diagram-wrap { flex: 1; overflow: auto; position: relative; padding: 16px; }
  .diagram-wrap .mermaid { transition: transform 0.15s ease; transform-origin: top left; cursor: default; }
  .diagram-wrap.is-zoomed { cursor: grab; }
  .diagram-wrap.is-panning { cursor: grabbing; user-select: none; }

  .zoom-controls {
    position: absolute; top: 8px; right: 8px; display: flex; gap: 2px;
    background: #1a1a1a; border: 1px solid #333; border-radius: 4px; padding: 2px; z-index: 10;
  }
  .zoom-controls button {
    width: 28px; height: 28px; border: none; background: transparent;
    color: #666; font-size: 14px; cursor: pointer; border-radius: 3px;
  }
  .zoom-controls button:hover { background: #252525; color: #ccc; }

  .legend { display: flex; flex-wrap: wrap; gap: 12px; padding: 8px 20px; border-top: 1px solid #222; font-size: 10px; color: #555; }
  .legend-item { display: flex; align-items: center; gap: 5px; }
  .legend-dot { width: 8px; height: 8px; border-radius: 2px; }

  .panel { background: #161616; border-left: 1px solid #222; overflow-y: auto; transition: width 0.2s, opacity 0.2s; padding: 20px; }
  .panel-closed .panel { width: 0; padding: 0; opacity: 0; overflow: hidden; }
  .panel-close { float: right; background: none; border: 1px solid #333; color: #666; font-size: 11px; padding: 2px 8px; border-radius: 3px; cursor: pointer; }
  .panel-close:hover { color: #ccc; border-color: #555; }
  .panel-label { font-size: 9px; text-transform: uppercase; letter-spacing: 1.5px; color: #555; margin-top: 16px; margin-bottom: 4px; }
  .panel-label:first-of-type { margin-top: 8px; }
  .panel-title { font-size: 15px; color: #eee; font-weight: 500; }
  .panel-file { font-size: 11px; color: #4a9eff; margin-top: 2px; }
  .panel-desc { font-size: 12px; color: #999; line-height: 1.5; }
  .panel-data { font-size: 11px; color: #aaa; background: #1c1c1c; border: 1px solid #282828; border-radius: 4px; padding: 8px 10px; white-space: pre-wrap; line-height: 1.5; }
  .panel-tag { display: inline-block; font-size: 10px; padding: 2px 6px; border-radius: 3px; margin: 2px 4px 2px 0; background: #3a1c1c; color: #ff8a8a; border: 1px solid #5a2a2a; }
  .panel-code { font-size: 11px; color: #bbb; background: #0d0d0d; border: 1px solid #222; border-radius: 4px; padding: 10px 12px; overflow-x: auto; line-height: 1.6; white-space: pre; }
  .panel-code .line-num { color: #444; margin-right: 12px; user-select: none; }
  .panel-empty { text-align: center; color: #444; font-size: 12px; margin-top: 40vh; transform: translateY(-50%); }

  .mermaid .node { cursor: pointer; }
  .mermaid .node:hover rect, .mermaid .node:hover polygon, .mermaid .node:hover circle { filter: brightness(1.3); }
  .mermaid .node.selected rect, .mermaid .node.selected polygon, .mermaid .node.selected circle { stroke: #fff; stroke-width: 2px; }
  .mermaid .edgePath.selected path { stroke: #fff !important; stroke-width: 2px !important; }

  /* Yourdon-DeMarco data store: authentic open-ended rectangle (top/bottom lines only, open sides) */
  .mermaid .node.store rect { fill: transparent !important; stroke: none !important; }
  .mermaid .node.store .label-container { border-top: 2px solid #fbbf24; border-bottom: 2px solid #fbbf24; border-left: none; border-right: none; }

  @media (max-width: 900px) {
    .layout { grid-template-columns: 1fr; grid-template-rows: 1fr auto; }
    .panel { border-left: none; border-top: 1px solid #222; max-height: 45vh; }
    .panel-closed .panel { max-height: 0; }
  }
</style>
</head>
<body>

<div class="layout panel-closed" id="layout">
  <div class="diagram-side">
    <div class="header">
      <h1>{title}</h1>
      <p>{description} — draft for threat-modeling prep, not a final artifact</p>
    </div>
    <div class="diagram-wrap" id="diagramWrap">
      <div class="zoom-controls">
        <button onclick="zoomDiagram(1.2)" title="Zoom in">+</button>
        <button onclick="zoomDiagram(0.8)" title="Zoom out">&minus;</button>
        <button onclick="resetZoom()" title="Reset">&#8634;</button>
      </div>
      <pre class="mermaid" id="diagram">
{mermaid_content}
      </pre>
    </div>
    <div class="legend">
      <div class="legend-item"><div class="legend-dot" style="background:#4a9eff"></div> API / entry point</div>
      <div class="legend-item"><div class="legend-dot" style="background:#4ade80"></div> Internal service</div>
      <div class="legend-item"><div class="legend-dot" style="background:#fbbf24"></div> Data store / external</div>
      <div class="legend-item"><div class="legend-dot" style="background:#c084fc"></div> Async / queue</div>
      <div class="legend-item">— thick edge = trust boundary crossing —</div>
    </div>
  </div>

  <div class="panel" id="panel">
    <div id="panelContent"><p class="panel-empty">Click a node or a boundary-crossing edge to inspect</p></div>
  </div>
</div>

<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs';
  mermaid.initialize({
    startOnLoad: true,
    theme: 'dark',
    flowchart: { useMaxWidth: false, htmlLabels: true, curve: 'basis' },
    securityLevel: 'loose'
  });

  setTimeout(() => {
    document.querySelectorAll('.mermaid .node').forEach(node => {
      node.style.cursor = 'pointer';
      node.addEventListener('click', () => {
        const nodeId = node.id?.replace(/^flowchart-/, '').replace(/-\d+$/, '') || '';
        selectItem(nodeId);
      });
    });
  }, 500);
</script>

<script>
  const ITEM_DATA = {node_data_json};

  let scale = 1;
  const wrap = document.getElementById('diagramWrap');
  const dia = () => document.querySelector('.mermaid');

  function zoomDiagram(factor) {
    scale = Math.min(Math.max(scale * factor, 0.3), 5);
    dia().style.transform = 'scale(' + scale + ')';
    wrap.classList.toggle('is-zoomed', scale > 1);
  }
  function resetZoom() { scale = 1; dia().style.transform = 'scale(1)'; wrap.classList.remove('is-zoomed'); }
  wrap.addEventListener('wheel', e => {
    if (!e.ctrlKey && !e.metaKey) return;
    e.preventDefault();
    zoomDiagram(e.deltaY < 0 ? 1.1 : 0.9);
  }, { passive: false });

  let panStart = null;
  wrap.addEventListener('mousedown', e => {
    if (e.target.closest('.zoom-controls')) return;
    if (scale <= 1) return;
    panStart = { x: e.clientX, y: e.clientY, sl: wrap.scrollLeft, st: wrap.scrollTop };
    wrap.classList.add('is-panning');
  });
  window.addEventListener('mousemove', e => {
    if (!panStart) return;
    wrap.scrollLeft = panStart.sl - (e.clientX - panStart.x);
    wrap.scrollTop = panStart.st - (e.clientY - panStart.y);
  });
  window.addEventListener('mouseup', () => { panStart = null; wrap.classList.remove('is-panning'); });

  function selectItem(itemId) {
    const data = ITEM_DATA[itemId];
    if (!data) return;

    document.getElementById('layout').classList.remove('panel-closed');
    document.querySelectorAll('.mermaid .node').forEach(n => n.classList.remove('selected'));
    const el = document.getElementById('flowchart-' + itemId + '-0') || document.querySelector('[id^="flowchart-' + itemId + '"]');
    if (el) el.classList.add('selected');

    const p = document.getElementById('panelContent');
    const layerColors = { api: '#4a9eff', service: '#4ade80', database: '#fbbf24', async: '#c084fc' };
    const layerColor = layerColors[data.layer] || '#888';

    let codeHtml = '';
    if (data.code) {
      const lines = data.code.split('\n');
      const startLine = data.line || 1;
      codeHtml = lines.map((l, i) => '<span class="line-num">' + (startLine + i) + '</span>' + escHtml(l)).join('\n');
    }

    const tags = (data.dataClassification || []).map(t => `<span class="panel-tag">${escHtml(t)}</span>`).join('');
    const checks = (data.checksTriggered || []).join(', ');

    p.innerHTML = `
      <button class="panel-close" onclick="closePanel()">close</button>
      <div class="panel-label">${data.role === undefined ? 'Boundary Crossing' : 'Node'}</div>
      <div class="panel-title" style="color:${layerColor}">${escHtml(data.label || data.id)}</div>
      ${data.file ? `<div class="panel-file">${escHtml(data.file)}:${data.line || '?'}</div>` : ''}
      ${data.trustZone ? `<div class="panel-label">Trust Zone</div><div class="panel-desc">${escHtml(data.trustZone)}</div>` : ''}
      ${data.description ? `<div class="panel-label">Description</div><div class="panel-desc">${escHtml(data.description)}</div>` : ''}
      ${tags ? `<div class="panel-label">Data Classification</div><div>${tags}</div>` : ''}
      ${checks ? `<div class="panel-label">Boundary Checks Triggered</div><div class="panel-desc">${escHtml(checks)}</div>` : ''}
      ${data.strideNotes ? `<div class="panel-label">STRIDE Notes</div><div class="panel-data">${escHtml(data.strideNotes)}</div>` : ''}
      ${data.reviewerNote ? `<div class="panel-label">Reviewer: Verify</div><div class="panel-data">${escHtml(data.reviewerNote)}</div>` : ''}
      ${data.code ? `<div class="panel-label">Evidence</div><pre class="panel-code">${codeHtml}</pre>` : ''}
    `;
  }

  function closePanel() {
    document.getElementById('layout').classList.add('panel-closed');
    document.querySelectorAll('.mermaid .node').forEach(n => n.classList.remove('selected'));
  }

  function escHtml(s) {
    return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
  }
</script>
</body>
</html>
```

## Rules (adapted from flow-diagram conventions)

- Never fabricate a node or edge — every one must trace to an actual import, function call, route/handler, env var, IaC manifest entry, or config value found during scanning (same rule as `SKILL.md` step 3, restated here because it governs the metadata too: the `code` field must be real evidence, not a plausible-looking guess).
- Keep diagrams focused. Past ~15-20 nodes, use `subgraph` clusters aggressively and prefer the Level 0/Level 1 layering from `microservices.md` rather than one flat diagram.
- External services and data stores are always terminal leaf nodes, `database`-layer colored (per `legend.md`) — don't trace into a third-party vendor's internals.
- When the codebase or entry point is ambiguous, ask the user to clarify rather than guessing at scope.
- Node IDs in Mermaid must match the keys in `ITEM_DATA` exactly (case-sensitive) or the click handlers silently fail.
- Always set `securityLevel: 'loose'` in the Mermaid config — required for the click handlers to attach.
- The `code` field should show the 2-5 most relevant lines (the actual call, decorator, or config entry), never a whole file.
