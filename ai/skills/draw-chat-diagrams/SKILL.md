---
name: draw-chat-diagrams
description: Load before drawing any diagram in a chat reply, such as a flow, dependency, architecture, or progress diagram. Says which diagram forms render in the Claude desktop app and in a terminal, and how to write an SVG data-URI image that renders in dark mode.
---

# Draw Chat Diagrams

Pick the diagram form from where the reply renders.

- In a terminal or when rendering support is unknown, draw a box-drawing diagram in a code block.
  Keep emoji out of the boxes, because an emoji is wider than one monospace cell and breaks the alignment.
- In the Claude desktop app, follow the rules below.
- In other chat clients, use the diagram format the host explicitly supports, such as Mermaid.

## What the Claude Desktop App Renders

The Claude desktop app's chat renders only part of GitHub-flavored Markdown.
Verified in the Code tab on 2026-11-12.

Renders inline:

- Tables, headings, bullets, bold, task checkboxes, and code blocks.
- Emoji, including emoji progress bars such as `🟩🟩🟩🟨⬜`.
- Markdown images whose URL is a `data:image/svg+xml` URI, either percent-encoded or base64, or an absolute local file path.
- PNG file cards sent as files.

Does not render:

- Mermaid code fences, and `.mmd` or `.svg` files sent as file cards.
- Raw HTML, including inline `<svg>` and `<details>`.
- GitHub alert callouts such as `> [!NOTE]`.
- `file://` image URLs.

## SVG Data-URI Images

Draw a flow, dependency, or architecture diagram as an SVG in a Markdown image with a percent-encoded data URI, written directly in the response.
It needs no tool call and no file, and SVG is lighter than PNG.
For example, `![Done](data:image/svg+xml,%3Csvg%20xmlns='http://www.w3.org/2000/svg'%20width='120'%20height='40'%20viewBox='0%200%20120%2040'%3E%3Crect%20width='120'%20height='40'%20rx='8'%20fill='%23c9f2c9'/%3E%3Ctext%20x='60'%20y='25'%20text-anchor='middle'%20font-size='14'%3E%E2%9C%85%20done%3C/text%3E%3C/svg%3E)` draws a green box labeled "✅ done".

- Quote attributes with single quotes, and percent-encode `<`, `>`, `#`, `%`, spaces, `(`, `)`, `{`, `}`, `@`, and non-ASCII characters such as emoji.
- Set `width`, `height`, and `viewBox`.
  A 760-pixel-wide diagram fits the chat.
- Leave the background transparent.
  The user uses dark mode, and the SVG's `@media (prefers-color-scheme: dark)` rules apply in the chat, so use them for text and line colors outside boxes.
  Give each box its own fill with dark text, and draw lines in a mid-gray such as `#8a8a8a`.
- Emoji in SVG text render in color.
- Write complete labels, because an ellipsis in a label reads as clipped text.
