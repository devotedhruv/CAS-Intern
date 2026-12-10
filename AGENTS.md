# Agent Instructions

## Project
- This is a plain HTML/CSS/JavaScript internship exercise repository; do not introduce a framework or build tool unless explicitly requested.
- Keep tasks as independent, dependency-free pages. Common patterns and runnable instructions are in [README.md](README.md).

## File Conventions
- Put JavaScript exercises in `js/*.html`, with HTML, CSS, and JavaScript kept together unless an existing page uses a separate JS or CSS file.
- Preserve the existing relative file structure and filenames; several pages link or import files with relative paths.
- Use semantic form labels and unique element IDs. Match the repository's use of `document.getElementById(...)` and inline event handlers or listeners appropriately for each page.
- Use `const`/`let`, `trim()` for text inputs, numeric conversion with `Number(...)`, and `textContent` for plain text or `innerHTML` only for intentional HTML output.
- Do not overwrite user work or complete intentionally unfinished exercise stubs unless the request explicitly asks for that implementation.

## Browser Behavior
- Run from a local server: `python3 -m http.server 8000` in the repository root, then open `http://localhost:8000`.
- HTTP is preferred for cookie examples in `cookie and forms/` because `file://` browser restrictions may prevent cookie behavior.
- When changing cookie logic, preserve encoding/decoding and clear expired or deleted data safely.

## Validation
- There is no package manager or automated test suite. Verify pages in a browser at desktop and mobile widths when UI changes are involved.
- Check form submission, browser console errors, navigation paths, and the relevant result/error states for the page changed.
- Keep changes small and explain what cannot be tested in the available environment.
