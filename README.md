# TextFormattor

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub](https://img.shields.io/badge/GitHub-TextFormattor-blue?logo=github)](https://github.com/sushrut007/TextFormattor)

A lightweight, **client-only** text formatting utility that converts plain text and Markdown into semantic HTML. Designed for simplicity, accessibility, and performance—no server required, no dependencies.

## ✨ Features

### Core Formatting
- **Markdown Support**: Full Markdown-ish syntax including headings, bold, italic, links, and code blocks
- **Multiple Heading Styles**:
  - ATX-style headings (`# Heading 1` through `#### Heading 4`)
  - Setext/underline headings (`===` for h1, `---` for h2)
  - ALL-CAPS auto-detection (3+ words with >60% uppercase)
  - Label-style headings (short lines ending with `:`)

### Text Formatting
- **Inline Formatting**: Bold (`**text**`), Italic (`*text*`), Inline code (`` `code` ``)
- **Block Elements**:
  - Unordered lists (`- item`)
  - Ordered lists (`1. item`)
  - Blockquotes (`> quote`)
  - Fenced code blocks with syntax highlighting (` ```js `)
  - Horizontal rules (`---`)

### Advanced Features
- **Markdown Tables**: GitHub-Flavored Markdown table support with alignment control
- **Multi-level Outlines**: Auto-detect numbered outlines (1.1, 1.1.1, etc.)
- **Syntax Highlighting**: Built-in lightweight highlighting for JavaScript, HTML, and CSS
- **Toggle Preview Modes**: Switch between rendered HTML and plain-text preview
- **Clipboard Management**:
  - Copy formatted HTML with rich-text fallback
  - Smart paste (plain text by default, hold Shift for rich formatting)
- **Undo/Redo**: Full history support with keyboard shortcuts
- **Session History**: Auto-save formatting sessions to browser localStorage
- **Export Options**:
  - Export as `.txt` (plain text)
  - Export as `.md` (Markdown)

### User Experience
- **Responsive Design**: Mobile-first layout that adapts from mobile to desktop
- **Dark/Light Theme Toggle**: Respects OS color scheme preference, persistent localStorage storage
- **Accessibility**:
  - ARIA labels and live regions for screen readers
  - Keyboard shortcuts for all major functions
  - Focus-visible indicators and high contrast colors
  - Full keyboard navigation support
- **Formatting Toolbar**: Quick-access buttons for common formatting tasks
- **Live Preview**: Real-time HTML rendering with synchronized scrolling
- **Status Feedback**: Real-time status messages and keyboard shortcut hints

## 🎮 Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+Enter` | Format text |
| `Ctrl+B` | Bold |
| `Ctrl+I` | Italic |
| `Ctrl+K` | Insert link |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `Ctrl+Shift+C` | Copy formatted HTML |
| `Shift+Paste` | Preserve HTML formatting when pasting |
| `Esc` | Close history panel |

## 🚀 Getting Started

### Installation
No installation required! Simply open `TextFormattor.html` in any modern web browser.

```bash
# Clone the repository
git clone https://github.com/sushrut007/TextFormattor.git
cd TextFormattor

# Open in browser
# macOS
open TextFormattor.html

# Linux
xdg-open TextFormattor.html

# Windows (PowerShell)
Invoke-Item TextFormattor.html
```

### Usage

1. **Paste or type** your text in the Input pane
2. **Use the formatting toolbar** or keyboard shortcuts to format
3. **View the preview** in real-time on the right pane
4. **Copy**, **export**, or **undo** as needed

#### Supported Text Formats

```markdown
# Heading 1              ## Heading 2
**bold**                 *italic*                 `inline code`
- bullet list           1. numbered list         > blockquote
```js
// fenced code block
```

Title
=====   (underline h1)

| Header 1 | Header 2 |
|----------|----------|
| Cell 1   | Cell 2   |

ALL CAPS THREE WORDS   (auto-detected as heading)

1.1 Outline item       1.1.1 Sub-outline item


## 🏗️ Architecture

### Single-File Design
- **No build process** required
- **No external dependencies** (pure vanilla JavaScript + CSS)
- **No server** needed—runs entirely in the browser
- **~400KB** total (including all styles and scripts inline)

### Code Organization

```
TextFormattor.html
├── <style>              CSS (mobile-first responsive, dark theme support)
├── <body>               Semantic HTML structure
│   ├── Header (toolbar + theme toggle)
│   ├── Main (two-pane layout: editor | preview)
│   ├── History Panel (slide-in drawer with localStorage persistence)
│   └── Footer (status messages + shortcuts)
└── <script>             Pure JavaScript (formatText, sanitizeHtml, etc.)
    ├── Utilities (escape, debounce, clipboard helpers)
    ├── Inline Formatting (bold, italic, links)
    ├── Block Parsing (headings, lists, tables, code blocks)
    ├── Syntax Highlighter (JS, HTML, CSS)
    ├── History Manager (undo/redo, localStorage)
    └── Event Handlers (toolbar, keyboard shortcuts, theme toggle)
```

### Key Functions

| Function | Purpose |
|----------|---------|
| `formatText(raw)` | Core formatter—converts raw text to semantic HTML |
| `sanitizeHtml(html)` | Security: strips dangerous tags and attributes |
| `syntaxHighlight(code, lang)` | Lightweight code highlighting (JS, HTML, CSS) |
| `processInline(line)` | Applies bold, italic, links to a text line |
| `detectList/Table/CodeFence()` | Block-level parsers |
| `applyFormat(fmt, editor, cb)` | Toolbar formatting actions |
| `htmlToMarkdown(html)` | Reverse transformation for export/copy |

## 🔒 Security

- **Lightweight Sanitization**: Strips `<script>`, `<style>`, event handlers, and dangerous URIs
- **No DOMPurify dependency**: For production use with untrusted input, integrate [DOMPurify](https://github.com/cure53/DOMPurify)
- **Content Security**: Allowed tags whitelist prevents XSS attacks
- **Attribute Filtering**: Style attributes limited to `font-size` only

**⚠️ Note**: For production deployments handling untrusted user input, replace the lightweight sanitizer with [DOMPurify](https://github.com/cure53/DOMPurify).

## 🎨 Customization

### Extending Heading Detection

Edit the following functions in the script to customize heading rules:

```javascript
// Markdown ATX headings (# through ####)
isMarkdownHeading(line)

// Setext/underline headings (=== or ---)
isUnderlineHeading(prevLine, line)

// ALL-CAPS detection (3+ words, >60% uppercase)
isAllCapsHeading(line)

// Label headings (short lines ending with ':')
isLabelHeading(line)
```

### Syntax Highlighter

To use Prism.js instead of the built-in highlighter:

```javascript
// Find this toggle near the top of the script
const ENABLE_SYNTAX_HIGHLIGHT = true;

// Replace syntaxHighlight() body with:
return ENABLE_SYNTAX_HIGHLIGHT
  ? Prism.highlight(code, Prism.languages[lang] || Prism.languages.plain, lang)
  : escapeHtml(code);
```

### Theme Customization

Modify CSS custom properties in `:root` for light theme:

```css
:root {
  --c-primary: #2563eb;      /* Primary color */
  --c-bg: #f7f8fa;           /* Background */
  --c-surface: #ffffff;      /* Surface/pane background */
  --c-text: #1a1a2e;         /* Text color */
  /* ... more variables ... */
}
```

For dark theme, customize `.dark-theme` selector properties.

## 📊 Browser Support

- **Chrome/Edge**: ✅ Full support
- **Firefox**: ✅ Full support
- **Safari**: ✅ Full support (iOS 13+)
- **Internet Explorer**: ❌ Not supported

## 📈 Performance

- **No external requests**: 100% self-contained
- **Zero dependencies**: Pure JavaScript
- **Optimized rendering**: Debounced preview updates (300ms)
- **Efficient history**: Max 50 undo/redo snapshots, localStorage caching
- **Minimal memory footprint**: ~2-5MB typical usage

## 📦 Export Formats

### Plain Text (.txt)
Exports the raw editor content as-is.

### Markdown (.md)
Converts formatted HTML back to readable Markdown with:
- Tables preserved as pipe-delimited format
- Headers, bold, italic, links restored
- Code blocks and blockquotes reformatted
- Clean, human-readable output

## 💾 Storage

- **History**: Stored in browser `localStorage` (max 30 sessions)
- **Theme preference**: Persisted across browser sessions
- **No server sync**: All data remains local to your device

## 🧪 Testing

The codebase exports key functions for Node.js/test environments:

```javascript
// Available exports
module.exports = {
  formatText,
  sanitizeHtml,
  escapeHtml,
  isMarkdownHeading,
  isUnderlineHeading,
  isAllCapsHeading,
  detectList,
  detectCodeFence,
  processInline,
};
```

To test in Node.js:

```javascript
const { formatText, sanitizeHtml } = require('./TextFormattor.html');
const result = formatText('# Hello\n**World**');
console.log(result);
```

## 📝 Use Cases

- **Blog Writers**: Quick Markdown preview before publishing
- **Note-Taking**: Format notes on-the-fly without leaving your browser
- **Documentation**: Convert plain text to semantic HTML for docs
- **Email Drafting**: Format rich text, copy HTML to email clients
- **Developers**: Lightweight alternative to heavy WYSIWYG editors
- **Educators**: Teach Markdown syntax interactively
- **Accessibility**: Simplified, distraction-free writing environment

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

### Development Tips

1. **No build step required**—edit `TextFormattor.html` directly
2. **Test in browser**—just reload the page
3. **Check console**—for any errors or warnings
4. **Keyboard shortcuts**—test accessibility features
5. **Dark mode**—ensure theme toggle works smoothly

## 📄 License

This project is licensed under the **MIT License**—see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Inspired by lightweight, client-side formatting tools
- Built with accessibility and performance in mind
- No frameworks, no bloat—just vanilla JavaScript

---

**Made with ❤️ by [sushrut007](https://github.com/sushrut007)**

For questions or suggestions, please open an [issue](https://github.com/sushrut007/TextFormattor/issues) or [discussion](https://github.com/sushrut007/TextFormattor/discussions).
