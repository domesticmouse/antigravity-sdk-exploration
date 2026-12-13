# Client-Side Markdown Editing & Rendering Options for an Alternate AI Interface

**Ticket:** [#2](https://github.com/domesticmouse/antigravity-sdk-exploration/issues/2) (Parent map [#1](https://github.com/domesticmouse/antigravity-sdk-exploration/issues/1))  
**Scope:** Browser-based client-side text editing, streaming Markdown response rendering, syntax highlighting, and extensibility for a Markdown-first alternate AI interface (editing Markdown prompts, displaying streaming Markdown responses, with code blocks as secondary).

---

## Executive Summary

For a Markdown-first alternate AI interface (interleaved editable/read-only regions, notebook-style cells, branching trees, collapsible tool/thinking blocks, and live streaming responses), the strongest architecture separates **editing** from **streaming response rendering**—or pairs a single extensible editor with an incremental renderer:

1. **Best raw / hybrid Markdown editor: CodeMirror 6** — modular (~50 KB gzipped with `basicSetup`, smaller when tree-shaken), framework-agnostic, first-class Lezer incremental Markdown + nested code-block parsing (`@codemirror/lang-markdown`), transaction-level partial read-only enforcement (`EditorState.changeFilter`), inline/block DOM widgets (`WidgetType` + `Decoration`), custom folding (`foldService`), and built-in diff/merge (`@codemirror/merge`). Ideal when Markdown source fidelity, keyboard-first UX, or Obsidian-style "live preview" hybrid editing matters.
2. **Best structured / WYSIWYG / block-document editor: ProseMirror (direct) or Tiptap (headless wrapper) / Milkdown (Markdown-native)** — ProseMirror's strict schema, `NodeView`s, `atom` nodes, and `Decoration`s make mixed editable/read-only documents and notebook/branching trees straightforward without locking into React. **Tiptap** lowers ProseMirror boilerplate with MIT-licensed core + `@tiptap/markdown` and React/Vue/vanilla `NodeView` renderers (watch out: collaboration/AI Toolkit/Track Changes are paid Pro add-ons). **Milkdown** pairs ProseMirror with `remark` for stronger Markdown round-tripping. **Lexical** is a strong alternative if you want Meta's WCAG-focused engine with a framework-agnostic core (~68–70 KB gzipped) and React `DecoratorNode`s.
3. **Best streaming Markdown response renderer:**
   - **React stack:** **Streamdown** (`vercel/streamdown`) — built specifically for LLM streaming, handling unterminated syntax (partial fences, bold, tables, links via `remend`), block-level memoization, and optional Shiki/KaTeX/Mermaid plugins. Alternatively, `marked.lexer` block-splitting + memoized `react-markdown` (`unified`/`remark`/`rehype`).
   - **Framework-agnostic stack:** **`markdown-it`** (fast CommonMark token pipeline, huge plugin ecosystem) or **`streaming-markdown`** (`thetarnav/streaming-markdown`) / **`marked`** with block-level memoization.
4. **Best code-block syntax highlighter:** **Shiki** with `shiki/core` + `createJavaScriptRegexEngine()` (fine-grained bundle, zero WASM, VS Code TextMate fidelity) when code quality matters; **PrismJS** or modular **Highlight.js** (`highlight.js/lib/core`) when strictly synchronous, minimal-footprint highlighting or language auto-detection is preferred.

---

## 1. Editor Families

### 1.1 Raw & Hybrid Markdown Editors

#### CodeMirror 6
- **Architecture & Markdown:** Modular, tree-shakeable TypeScript/ES packages (`@codemirror/state`, `@codemirror/view`, `@codemirror/language`) built around an immutable state/transaction model and the incremental **Lezer** parser ([CodeMirror System Guide](https://codemirror.net/docs/guide/)). `@codemirror/lang-markdown` parses CommonMark and GFM out of the box and supports nested language parsers inside fenced code blocks (e.g., `@codemirror/lang-javascript`) ([`@codemirror/lang-markdown`](https://github.com/codemirror/lang-markdown)).
- **Extensibility for alternate AI interfaces:**
  - **Custom inline/block widgets & decorations:** `Decoration.mark`, `Decoration.replace`, and `Decoration.widget` with `WidgetType` inject arbitrary DOM elements (chips, citations, tool-call cards, interactive controls) without mutating document text; `WidgetType.ignoreEvent` lets interactive DOM controls handle focus/clicks natively ([CodeMirror Decorations](https://codemirror.net/docs/ref/#view.Decoration), [`WidgetType`](https://codemirror.net/docs/ref/#view.WidgetType)).
  - **Mixed editable / read-only regions:** Global read-only via `EditorState.readOnly` / `EditorView.editable`, plus granular range locking via `EditorState.changeFilter` or `EditorState.transactionFilter` to reject edits touching locked spans (e.g., past assistant turns or system headers) ([`EditorState.changeFilter`](https://codemirror.net/docs/ref/#state.EditorState^changeFilter)).
  - **Collapsible sections & diffs:** Custom folding via `foldService` (`@codemirror/language`) for heading or custom block folding ([`foldService`](https://codemirror.net/docs/ref/#language.foldService)), and side-by-side/unified diffs with accept/revert chunks via `@codemirror/merge` (`MergeView`) ([`@codemirror/merge`](https://github.com/codemirror/merge)).
- **Framework, bundle, keyboard, a11y:** Framework-agnostic vanilla TS/JS. `basicSetup` is ~50 KB minified+gzipped, and custom builds tree-shake smaller ([CodeMirror Docs](https://codemirror.net/docs/)). Composable `keymap` facets (`defaultKeymap`, `historyKeymap`, `searchKeymap`, `completionKeymap`) ([`@codemirror/view` keymap](https://codemirror.net/docs/ref/#view.keymap)). Uses native `contenteditable` with ARIA roles and selection synchronization for screen readers and mobile touch support ([CodeMirror Guide](https://codemirror.net/docs/guide/)).
- **Trade-off:** Excels at raw Markdown and Obsidian-style "live preview" (hiding syntax tokens outside the active cursor line via `Decoration.replace`), but does not enforce a structural block schema—if you want drag-and-drop rich blocks or non-Markdown nested trees, a ProseMirror-based editor is more natural.

#### Monaco Editor
- **Architecture & Markdown:** The VS Code editor packaged for the web (`microsoft/monaco-editor`). Ships built-in Monarch tokenization for Markdown, but only syntax-highlights raw text—no native WYSIWYG or live Markdown rendering ([Monaco Editor](https://microsoft.github.io/monaco-editor/)).
- **Extensibility:** Supports programmatic **View Zones** (`changeViewZones`) to inject blank vertical space/widgets between lines (used for inline diffs, code lenses, and embedded widgets) and decorations, though tracking line wrapping and folded regions around view zones requires manual layout bookkeeping ([`microsoft/monaco-editor`](https://github.com/microsoft/monaco-editor)).
- **Framework, bundle, keyboard, a11y:** Framework-agnostic, strong desktop accessibility (NVDA/VoiceOver paging strategy, Command Palette `F1`, tab-trapping toggle `Ctrl+M`, high-contrast themes) ([Monaco Accessibility Docs](https://github.com/microsoft/monaco-editor)). **Major drawbacks for this use case:** heavy bundle footprint (~950 KB–1.1 MB+ gzipped for `editor.main` plus web workers, unless aggressively carved down via `editor.api`) and **no official mobile/touch browser support** ([Monaco README / FAQ](https://github.com/microsoft/monaco-editor)).
- **Trade-off:** Overkill when code blocks are secondary and Markdown prose + lightweight UX are primary.

---

### 1.2 WYSIWYG, Structured & Block-Based Markdown Editors

#### ProseMirror
- **Architecture & Markdown:** Framework-agnostic rich-text toolkit built on an immutable, strictly schema-validated document tree (`Node`s and flat inline `Mark`s) ([ProseMirror Guide](https://prosemirror.net/docs/guide/)). `prosemirror-markdown` provides a CommonMark schema, `MarkdownParser` (backed by `markdown-it`), and `MarkdownSerializer` ([`prosemirror-markdown`](https://github.com/ProseMirror/prosemirror-markdown)).
- **Extensibility:**
  - `NodeView`s allow mounting arbitrary DOM or framework components (interactive widgets, collapsible blocks, code editors) with optional `contentDOM` for nested editable regions ([ProseMirror `NodeView`](https://prosemirror.net/docs/ref/#view.NodeView)).
  - `atom: true` nodes act as indivisible, non-editable selectable units (ideal for read-only tool outputs, citations, or locked response blocks) ([ProseMirror Schema](https://prosemirror.net/docs/guide/#schema)).
  - `Decoration`s (`inline`, `widget`, `node`) support overlays, search highlights, and collaborative cursors without altering document state ([ProseMirror Decorations](https://prosemirror.net/docs/ref/#view.Decoration)).
  - `filterTransaction` on plugins can enforce read-only regions at the transaction layer.
- **Framework, bundle, a11y:** Framework-agnostic, modular packages, strong TypeScript types, semantic HTML output via `toDOM` (though custom `NodeView`s require manual ARIA/keyboard wiring).
- **Trade-off:** Highest control and zero commercial lock-in, but requires building your own UI chrome, keymaps, and GFM extensions.

#### Tiptap
- **Architecture & Markdown:** Headless, framework-agnostic wrapper over ProseMirror with a friendlier extension API ([Tiptap Docs](https://tiptap.dev/docs)). Official `@tiptap/markdown` extension provides bidirectional Markdown parsing/serialization (using the `marked` lexer mapped to extension handlers) ([Tiptap Markdown Extension](https://tiptap.dev/docs/editor/markdown)).
- **Extensibility:** First-class `NodeView` adapters for **React** (`ReactNodeViewRenderer` + `<NodeViewWrapper>`), **Vue** (`VueNodeViewRenderer`), and **Vanilla JS** ([Tiptap Node Views](https://tiptap.dev/docs/editor/extensions/custom-extensions/node-views)).
- **Licensing caveat:** Core framework and standard extensions are **MIT open-source**; however, Tiptap's official **AI Toolkit**, **Track Changes**, **Comments**, and managed cloud collaboration are **paid Tiptap Platform / Pro** offerings (open-source self-hosted collaboration is available separately via Hocuspocus) ([Tiptap Pricing](https://tiptap.dev/pricing)).
- **Trade-off:** Fastest path to a custom ProseMirror editor across frameworks; avoid coupling to paid Pro extensions if staying strictly OSS.

#### Milkdown
- **Architecture & Markdown:** Plugin-driven, headless, framework-agnostic WYSIWYG Markdown editor combining **ProseMirror** (editing/state) with **remark** (Markdown AST parsing/serialization) ([Milkdown Docs](https://milkdown.dev/docs/guide/why-milkdown), [`Milkdown/milkdown`](https://github.com/Milkdown/milkdown)). Ships `@milkdown/crepe` as a batteries-included pre-styled editor with slash menus, code blocks, math, and tables ([Milkdown Crepe](https://milkdown.dev/docs/guide/getting-started)).
- **Extensibility:** Everything is a plugin; integrates with React, Vue, or Vanilla JS. Because it is built on `remark`, Markdown round-tripping and GFM fidelity are first-class design goals rather than an afterthought.
- **Trade-off:** Smaller ecosystem than Tiptap/ProseMirror, and custom non-Markdown block types still require wiring both ProseMirror nodes and `remark` serializers.

#### Lexical
- **Architecture & Markdown:** Meta's extensible text editor framework with a **dependency-free, framework-agnostic core** (`lexical`, ~68–70 KB min+gzip) and optional framework bindings (`@lexical/react`) ([Lexical Docs](https://lexical.dev/docs/intro), [`facebook/lexical`](https://github.com/facebook/lexical)). `@lexical/markdown` provides modular `TRANSFORMERS` for live Markdown shortcuts, import, and export ([Lexical Markdown](https://lexical.dev/docs/packages/lexical-markdown)).
- **Extensibility:** `DecoratorNode` hosts custom inline or block UI components (e.g., interactive widgets, embeds, read-only cards) via `createDOM()` and `decorate()` ([Lexical Nodes](https://lexical.dev/docs/concepts/nodes)).
- **Accessibility:** Designed around WCAG compliance and screen-reader compatibility across `contenteditable` edge cases ([Lexical Docs](https://lexical.dev/docs/intro)).
- **Trade-off:** Core is framework-agnostic, but the richest official bindings and community plugins are heavily **React-centric**. Markdown support is transformer-based (great for shortcuts/standard Markdown, more work for lossless custom Markdown round-trips than `remark`/CodeMirror).

#### BlockNote
- **Architecture & Markdown:** Open-source, Notion-style block editor built on **ProseMirror → Tiptap → `@blocknote/core` / `@blocknote/react`** ([BlockNote Docs](https://www.blocknotejs.org/docs), [`TypeCellOS/BlockNote`](https://github.com/TypeCellOS/BlockNote)).
- **Extensibility:** High-level `createBlockNoteSpec` API lets you define custom interactive blocks as React components and wire them into the slash menu without writing low-level ProseMirror NodeViews ([BlockNote Custom Blocks](https://www.blocknotejs.org/docs/features/custom-schemas/custom-blocks)).
- **Markdown caveat:** Official docs explicitly note that Markdown import/export (`tryParseMarkdownToBlocks`) is **lossy** because BlockNote's block tree does not map 1:1 to all Markdown constructs; native JSON is recommended for lossless persistence ([BlockNote Markdown](https://www.blocknotejs.org/docs/features/import/markdown)).
- **Trade-off:** Great if you explicitly want a Notion-style block UX in React, but a poor fit if Markdown is the canonical source of truth.

#### Plate
- **Architecture & Markdown:** React-only headless editor framework built on **Slate**, distributed with a `shadcn/ui`-style copy-into-repo component registry ([Plate Docs](https://platejs.org/docs), [`udecode/plate`](https://github.com/udecode/plate)).
- **Extensibility & AI:** Ships `@platejs/markdown` (CommonMark, GFM via `remark-gfm`, MDX, custom element round-tripping) ([Plate Markdown](https://platejs.org/docs/markdown)) and `@platejs/ai` (`AIPlugin`, `AIChatPlugin`, streaming `ai-node` highlights) wired for the Vercel AI SDK ([Plate AI](https://platejs.org/docs/ai)).
- **Trade-off:** **Strictly React-only** and tied to Slate's mutable/normalized tree model and `shadcn/ui` conventions; heavier conceptual surface area if you aren't building a full React+shadcn document suite.

---

### 1.3 Lightweight & Native Approaches

- **`<textarea>` (with optional syntax-highlight backdrop / preview toggle):** Zero bundle overhead, native mobile/IME/accessibility support, trivial to mount per cell (e.g., notebook prompt cells). Cannot render inline widgets, collapsible regions, or mixed read-only/editable spans inside the same control.
- **Raw `contenteditable`:** Total DOM freedom, but notorious cross-browser selection, undo-stack, and IME bugs—which is why ProseMirror, Lexical, and CodeMirror 6 exist ([MDN EditContext overview](https://developer.mozilla.org/en-US/docs/Web/API/EditContext_API)).
- **W3C EditContext API:** Modern platform API separating text/IME state from DOM rendering, but currently **Chromium-only** (Chrome/Edge 121+; unsupported in Firefox and Safari) ([MDN EditContext API](https://developer.mozilla.org/en-US/docs/Web/API/EditContext_API)). Not viable as a cross-browser primary editing engine today.

---

## 2. Streaming-Safe Markdown Response Renderers

LLM responses arrive token-by-token, which breaks naive parsers in two ways:
1. **Unterminated syntax mid-stream** (e.g., unclosed ` ``` `, `**bold`, partial Markdown tables or `[link](ht...`) causes flicker or raw syntax leaks.
2. **$O(n^2)$ re-parsing and re-rendering** when the entire cumulative response string is re-parsed and re-highlighted on every token chunk.

### Leading Options

| Library / Pattern | Architecture | Streaming-Safe? | Framework | Primary Source |
| :--- | :--- | :--- | :--- | :--- |
| **Streamdown** (`vercel/streamdown`) | React drop-in for `react-markdown` + `remend` incomplete-syntax completion + block memoization + optional Shiki/KaTeX/Mermaid plugins | **Yes (native)** — handles unclosed fences, bold, tables, links; memoizes finalized blocks | React | [github.com/vercel/streamdown](https://github.com/vercel/streamdown), [streamdown.ai](https://streamdown.ai/) |
| **`marked.lexer` + memoized `react-markdown`** | Split cumulative Markdown into top-level blocks with `marked.lexer()`, wrap each block in `React.memo` rendering `react-markdown` (`unified`/`remark`/`rehype`) | **Yes (pattern)** — only the trailing active block re-renders; still benefits from a pre-pass like `remend` for partial inline syntax | React (pattern adapts to any framework) | [AI SDK Cookbook](https://ai-sdk.dev/cookbook/next/markdown-chatbot-with-memoization), [github.com/remarkjs/react-markdown](https://github.com/remarkjs/react-markdown) |
| **`unified` / `remark` / `rehype`** | Composable AST pipeline (`mdast` → `hast` → HTML / framework VDOM) | **Requires wrapper** (block-splitting + incomplete-syntax handling) | Framework-agnostic | [unifiedjs.com](https://unifiedjs.com/), [github.com/remarkjs/remark](https://github.com/remarkjs/remark), [github.com/rehypejs/rehype](https://github.com/rehypejs/rehype) |
| **`markdown-it`** | Fast CommonMark token-stream parser → HTML string; rich plugin ecosystem | **Requires wrapper** (block-splitting; outputs HTML string, so sanitize / diff carefully) | Framework-agnostic | [github.com/markdown-it/markdown-it](https://github.com/markdown-it/markdown-it) |
| **`marked`** | Very fast low-level lexer + HTML compiler (`marked.use()`) | **Lexer is ideal** for block-splitting; full HTML output needs sanitization/diffing | Framework-agnostic | [github.com/markedjs/marked](https://github.com/markedjs/marked), [marked.js.org](https://marked.js.org/) |
| **`streaming-markdown`** (`thetarnav/streaming-markdown`) | Lightweight optimistic incremental parser feeding DOM/custom renderer chunk-by-chunk | **Yes (native)** — incremental by design | Framework-agnostic | [github.com/thetarnav/streaming-markdown](https://github.com/thetarnav/streaming-markdown) |

**Key takeaway:** If using React, **Streamdown** eliminates almost all custom streaming glue code while keeping `react-markdown`-style component overrides (so you can swap `<code>`, `<table>`, or custom directives for interactive UI). If staying framework-agnostic, pair **`marked.lexer` + `markdown-it`** (with block memoization and sanitization) or **`streaming-markdown`**.

---

## 3. Code-Block Syntax Highlighters

Because code blocks are **secondary** in this interface, bundle weight and non-blocking streaming performance matter more than IDE-grade language coverage.

| Highlighter | Grammar / Engine | Execution | Bundle & Tree-Shaking | Key Trade-Off | Primary Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Shiki** | VS Code TextMate grammars; supports Oniguruma WASM **or** native **JS RegExp engine** (`createJavaScriptRegexEngine`) | Async init (lazy grammar loading); sync `codeToHtml` once loaded | Fine-grained via `shiki/core` + explicit `@shikijs/langs/*` & `@shikijs/themes/*`; JS engine eliminates WASM payload | Best visual fidelity and VS Code theme parity; default root import is heavy—must use `shiki/core` + JS regex engine on the client | [shiki.style/guide/bundles](https://shiki.style/guide/bundles), [shiki.style/guide/regex-engines](https://shiki.style/guide/regex-engines) |
| **PrismJS** | Custom regex grammars + rich plugin system | **Strictly synchronous** (`Prism.highlight`) | Very small core (~10–20 KB min) + per-language imports (~1–30 KB each) | Fast, zero-WASM, predictable sync rendering during streaming; no built-in language auto-detection | [prismjs.com](https://prismjs.com/), [github.com/PrismJS/prism](https://github.com/PrismJS/prism) |
| **Highlight.js** | Regex grammars + statistical language auto-detection (190+ languages) | **Synchronous** (`hljs.highlight`) | Default bundle is large, but `highlight.js/lib/core` + explicit language imports trims to ~50 KB | Best when LLMs omit fenced code-block language tags (built-in auto-detection); fewer UI plugins than Prism | [highlightjs.org](https://highlightjs.org/), [github.com/highlightjs/highlight.js](https://github.com/highlightjs/highlight.js) |
| **Lezer** (CodeMirror) | Incremental LR parser trees | Synchronous & incremental | Modular `@codemirror/lang-*` | Free if already using CodeMirror 6 for editing; overkill as a standalone read-only highlighter | [codemirror.net](https://codemirror.net/docs/) |

---

## 4. Comparison Matrix (Editors)

| Candidate | Family | Markdown Fidelity | Extensibility (Widgets / Mixed RO / Folding / Diffs) | Framework Coupling | Footprint (Core) | TS & A11y |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CodeMirror 6** | Raw / Hybrid | **Lossless** (Lezer CommonMark + GFM + nested code langs) | **Excellent** (`WidgetType`, `Decoration`, `changeFilter`, `foldService`, `@codemirror/merge`) | **Agnostic** | ~50 KB gzip (`basicSetup`); smaller custom | First-class TS; strong a11y + mobile |
| **Monaco** | Raw code IDE | Highlighting only (no rich preview) | Good (`ViewZones`, inline diffs), heavier layout glue | **Agnostic** | ~950 KB–1.1 MB+ gzip + workers | First-class TS; strong desktop a11y, **no mobile** |
| **ProseMirror** | Structured / WYSIWYG | Good via `prosemirror-markdown` (`markdown-it`) | **Excellent** (`NodeView`, `atom` nodes, `Decoration`, `filterTransaction`) | **Agnostic** | Modular, lean core | Strong TS; semantic HTML, manual NodeView a11y |
| **Tiptap** | Structured / WYSIWYG (PM) | Good via `@tiptap/markdown` (`marked` lexer) | **Excellent** (React/Vue/Vanilla `NodeView`s); AI/Track Changes are **paid Pro** | **Agnostic** (React/Vue/Vanilla) | Moderate (PM + Tiptap core) | First-class TS; inherits PM a11y |
| **Milkdown** | WYSIWYG Markdown (PM + remark) | **Strong** (`remark` AST round-trip) | Good (plugin-driven; Crepe preset) | **Agnostic** | Moderate (PM + remark) | Good TS; inherits PM a11y |
| **Lexical** | Structured / WYSIWYG | Moderate (`@lexical/markdown` transformers) | Strong (`DecoratorNode` inline/block) | Agnostic core; **React-first** ecosystem | ~68–70 KB gzip core | Strong TS; **WCAG-first** a11y |
| **BlockNote** | Block / Notion-style (Tiptap) | **Lossy** (JSON recommended for persistence) | Very ergonomic custom React blocks + slash menu | **React-centric** | Heavier (PM + Tiptap + BlockNote) | Good TS; inherits PM a11y |
| **Plate** | Block / WYSIWYG (Slate) | Strong (`@platejs/markdown` + GFM/MDX) | Strong (`shadcn/ui` ownership + `@platejs/ai`) | **React-only** | Moderate–heavy | Strong TS; depends on shadcn/Slate components |
| **`<textarea>`** | Native | Lossless plain text | None inside control (compose externally via cells) | **Agnostic** | 0 KB | Native a11y & mobile |

---

## 5. Tailored Recommendations for an Alternate AI Interface

The right choice depends on which **interface metaphor** we prototype first:

1. **Notebook / Interleaved Cells / Branching Graph UI (Most versatile default):**
   - Treat each prompt cell, assistant response, tool call, or branch node as an independent UI unit rather than forcing everything into one giant `contenteditable` tree.
   - **Prompt input:** **CodeMirror 6** (lean custom bundle with `@codemirror/lang-markdown`) for multi-line Markdown prompts, slash/mention autocomplete, and keyboard shortcuts—or a lightweight `<textarea>` for minimal prototypes before upgrading to CM6.
   - **Streaming response display:** **Streamdown** (if React) with fine-grained **Shiki** (`shiki/core` + JS regex engine) for code blocks, or **`marked.lexer` + `markdown-it`** + **PrismJS/Highlight.js** if framework-agnostic.
   - **Why:** Keeps streaming responses fast and flicker-free, makes collapsible tool/thinking blocks and branching DAGs trivial in the host UI framework, and preserves lossless Markdown.

2. **Single-Canvas "Document-as-Conversation" (Interleaved editable/read-only document):**
   - **Raw/Hybrid Markdown document (Obsidian-style):** **CodeMirror 6** using `EditorState.changeFilter` to lock past assistant turns, `WidgetType` decorations for collapsible tool outputs / branch buttons, and `Decoration.replace` for live-preview rendering outside the active cursor.
   - **Rich WYSIWYG document:** **Tiptap (MIT core only)** or **ProseMirror** directly (or **Milkdown** if Markdown round-tripping is strict), using `atom: true` custom `NodeView`s for read-only/streaming assistant response blocks and editable nodes for user prompts.

3. **Avoid for this use case:**
   - **Monaco** (too heavy, no mobile support, built for IDE code editing rather than Markdown prose).
   - **BlockNote** (explicitly lossy Markdown round-tripping conflicts with a Markdown-first design).
   - **Raw `contenteditable` / EditContext** (cross-browser editing bugs or Chromium-only availability).
