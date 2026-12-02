# Diagram Studio

A browser-based tool that turns a text description into an editable Excalidraw diagram, with multiple tabs, canvas size presets and export to PNG, SVG and JSON.

**Live demo:** https://diagram-studio-nine.vercel.app

## What it does

- Generates an Excalidraw diagram from a prompt, using Claude through your own Anthropic API key.
- Generates a series of connected diagrams (slides) from one prompt, where each diagram continues the previous one.
- Gives you the full Excalidraw editor, so every generated diagram can be edited by hand, and you can also draw from scratch.
- Manages several diagrams in tabs and offers size presets (phone portrait, phone landscape, desktop HD, desktop full, free canvas).
- Exports a single diagram as PNG, SVG or JSON, or all tabs at once as a ZIP.

## How it works and where your data goes

The app is a static front end. There is no server of ours and no database.

- To generate a diagram, your prompt and the app's instructions are sent from your browser directly to the Anthropic API (`api.anthropic.com`) with your own API key. Anthropic processes that request under your account and its own terms.
- Your API key is stored in your browser's `localStorage` (key `anthropic_api_key`) and is sent only to Anthropic. Anyone with access to your browser profile can read it, so use a key with a spend limit and remove it on shared computers.
- Diagrams are held in memory in the open tab. They are not saved: refreshing or closing the tab erases them, so export what you want to keep.
- The page loads its fonts from Google Fonts, so Google sees an ordinary page request from your browser.
- The repository contains no analytics code.

Using the editor and exports without generating anything makes no call to Anthropic.

## Run it locally

```bash
npm install --legacy-peer-deps   # the deploy config also uses this flag
npm run dev                      # development server
npm run build                    # type-check and production build into dist/
npm run lint                     # ESLint
```

No environment variables are needed: the key is entered in the app. The `.env.example` file in the repository lists `VITE_ANTHROPIC_API_KEY`, but the code does not read it. Node.js 20.19 or newer is recommended.

## Stack

React 19, TypeScript, Vite, Tailwind CSS, Excalidraw (`@excalidraw/excalidraw`), Anthropic SDK (browser mode), JSZip, file-saver.

## Limitations

- Needs your own Anthropic API key to generate diagrams; each generation costs tokens on your account. The model (`claude-sonnet-4-6`) is hard-coded.
- Model output is parsed as JSON. If a long response is cut off, the app keeps only the complete elements, so large diagrams can come back partial. Treat generated diagrams as a first draft and finish them in the editor.
- Diagrams are not persisted between sessions.
- There are no automated tests.

## Status

Stable free tool. Issues are welcome; there is no feature roadmap.

## License

The code in this repository is licensed under [Apache-2.0](LICENSE). You may use, copy and change it.

Built by Sofía Salazar Mora with Claude Code as pair programmer. A free tool by [Agenticsis](https://agenticsis.ch).
