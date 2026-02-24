---
name: MediumRenderer
description: Format blog posts as self-contained HTML files optimized for copy-pasting into Medium. Use when the user asks to write a blog post, format an article for Medium, or create a Medium-ready HTML file.
license: MIT
---

# Medium Blog Formatter

Generate blog articles as **self-contained HTML files** styled to mimic Medium's reading experience. The output is designed so the user can open the file in a browser, review it, and copy-paste the rendered content directly into the Medium editor with formatting preserved.

## Output Format

Always produce a single `.html` file. NEVER output raw markdown — Medium's editor mangles pasted markdown but preserves rich text copied from a rendered HTML page.

**Feature Image:** Generate a catchy feature image based on the article's content. Embed this image in the HTML (using base64 or an accessible URL) right after the title/subtitle. The user will be able to see, copy, or download it directly from the page using the provided UI elements.

## Design Language

The preview file has a deliberate design system. Aesthetic direction: **editorial/literary** — warm, serif-forward, like a well-edited tech publication. Not a generic blog, not a dark-mode dashboard.

**Design tokens (defined as CSS variables in every template):**

The template respects the OS light/dark preference via `@media (prefers-color-scheme: dark)`. All color values are tokenized so the dark theme is a single `:root` override — no duplicate rules.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `#ffffff` | `#141413` | Page background |
| `--ink` | `#1c1c1a` | `#f0ede8` | Headings, strong text |
| `--text` | `#2e2e2b` | `#ccc9c2` | Body copy |
| `--muted` | `#6a6a66` | `#7a7a74` | Blockquotes, captions |
| `--border` | `#dedad2` | `#2e2e2a` | Dividers, code borders |
| `--surface` | `#f8f6f2` | `#1e1e1b` | Code block backgrounds |
| `--accent` | `#1a8917` | `#4caf50` | Links, copy button |
| `--font-body` | `'Lora', Georgia, serif` | — | All body text |
| `--font-display` | `'Playfair Display', Georgia, serif` | — | h1 only |

**Typography scale:**

- `h1`: `var(--font-display)`, 2.2em, line-height 1.2 — the article title
- `h2`: `var(--font-body)`, 1.45em — section headings
- `h3`: `var(--font-body)`, 1.15em — subsections, use sparingly
- Body: `var(--font-body)`, 19px, line-height 1.85 — optimized for long-form reading

**Rationale:** Lora is a reading font built for screens — it has optical corrections that make long paragraphs comfortable. Playfair Display gives the title editorial weight. Together they avoid the generic sans-serif blog look without adding complexity. Both load from Google Fonts via a single import — the only external dependency allowed.

## HTML Template

Use this exact skeleton for every article:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ARTICLE_TITLE</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,600;1,400&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #ffffff;
    --ink: #1c1c1a;
    --text: #2e2e2b;
    --muted: #6a6a66;
    --border: #dedad2;
    --surface: #f8f6f2;
    --accent: #1a8917;
    --font-body: 'Lora', Georgia, serif;
    --font-display: 'Playfair Display', Georgia, serif;
  }
  @media (prefers-color-scheme: dark) {
    html:not([data-theme="light"]) {
      --bg: #141413;
      --ink: #f0ede8;
      --text: #ccc9c2;
      --muted: #7a7a74;
      --border: #2e2e2a;
      --surface: #1e1e1b;
      --accent: #4caf50;
    }
  }
  html[data-theme="dark"] {
    --bg: #141413;
    --ink: #f0ede8;
    --text: #ccc9c2;
    --muted: #7a7a74;
    --border: #2e2e2a;
    --surface: #1e1e1b;
    --accent: #4caf50;
  }
  body {
    font-family: var(--font-body);
    max-width: 680px;
    margin: 48px auto;
    padding: 0 24px 80px;
    line-height: 1.85;
    color: var(--text);
    background: var(--bg);
    font-size: 19px;
  }
  h1 {
    font-family: var(--font-display);
    font-size: 2.2em;
    line-height: 1.2;
    color: var(--ink);
    margin-bottom: 0.3em;
  }
  h2 {
    font-family: var(--font-body);
    font-size: 1.45em;
    font-weight: 600;
    color: var(--ink);
    margin-top: 2.2em;
  }
  h3 {
    font-family: var(--font-body);
    font-size: 1.15em;
    font-weight: 600;
    color: var(--ink);
    margin-top: 1.8em;
  }
  pre {
    background: var(--surface);
    border: 1px solid var(--border);
    padding: 18px;
    overflow-x: auto;
    font-size: 14px;
    line-height: 1.6;
    border-radius: 4px;
  }
  code {
    background: var(--surface);
    border: 1px solid var(--border);
    padding: 2px 6px;
    border-radius: 3px;
    font-size: 0.88em;
  }
  pre code { background: none; border: none; padding: 0; font-size: inherit; }
  blockquote {
    border-left: 3px solid var(--border);
    margin-left: 0;
    padding-left: 20px;
    color: var(--muted);
    font-style: italic;
  }
  hr { border: none; border-top: 1px solid var(--border); margin: 2.4em 0; }
  a { color: var(--accent); }
  strong { color: var(--ink); }
  #copy-btn {
    position: fixed;
    bottom: 24px;
    right: 24px;
    background: var(--accent);
    color: #fff;
    border: none;
    padding: 14px 24px;
    font-family: var(--font-body);
    font-size: 15px;
    font-weight: 600;
    border-radius: 40px;
    cursor: pointer;
    box-shadow: 0 4px 14px rgba(0,0,0,0.18);
    z-index: 9999;
    transition: background 0.2s, transform 0.1s;
  }
  #copy-btn:hover { background: #147012; transform: scale(1.03); }
  #copy-btn:active { transform: scale(0.97); }
  #theme-btn {
    position: fixed;
    top: 24px;
    right: 24px;
    background: var(--surface);
    color: var(--ink);
    border: 1px solid var(--border);
    width: 48px;
    height: 48px;
    font-size: 20px;
    border-radius: 50%;
    cursor: pointer;
    box-shadow: 0 4px 14px rgba(0,0,0,0.12);
    z-index: 9999;
    transition: background 0.2s, transform 0.1s;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  #theme-btn:hover { transform: scale(1.08); }
  #theme-btn:active { transform: scale(0.94); }
  .feature-image-container {
    margin: 32px 0;
    text-align: center;
  }
  .feature-image-container img {
    max-width: 100%;
    border-radius: 8px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  }
  .image-actions {
    margin-top: 12px;
    display: flex;
    justify-content: center;
    gap: 12px;
  }
  .image-actions button {
    background: var(--surface);
    color: var(--text);
    border: 1px solid var(--border);
    padding: 8px 16px;
    border-radius: 20px;
    font-size: 14px;
    cursor: pointer;
    transition: background 0.2s;
  }
  .image-actions button:hover {
    background: var(--border);
  }
</style>
</head>
<body>

<!-- ARTICLE CONTENT HERE -->

<button id="theme-btn" onclick="toggleTheme()" title="Toggle light/dark mode"></button>
<button id="copy-btn" onclick="copyArticle()">I've read it, copy now</button>

<script>
(function () {
  const saved = localStorage.getItem('theme');
  const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
  const isDark = saved === 'dark' || (!saved && prefersDark);
  if (isDark) document.documentElement.setAttribute('data-theme', 'dark');
  document.getElementById('theme-btn').textContent = isDark ? '☀️' : '🌙';
})();

function toggleTheme() {
  const html = document.documentElement;
  const btn = document.getElementById('theme-btn');
  const isDark = html.getAttribute('data-theme') === 'dark'
    || (!html.getAttribute('data-theme') && window.matchMedia('(prefers-color-scheme: dark)').matches);
  if (isDark) {
    html.setAttribute('data-theme', 'light');
    btn.textContent = '🌙';
    localStorage.setItem('theme', 'light');
  } else {
    html.setAttribute('data-theme', 'dark');
    btn.textContent = '☀️';
    localStorage.setItem('theme', 'dark');
  }
}

function copyArticle() {
  const btn = document.getElementById('copy-btn');
  const themeBtn = document.getElementById('theme-btn');
  btn.style.display = 'none';
  themeBtn.style.display = 'none';
  const range = document.createRange();
  range.selectNodeContents(document.body);
  const sel = window.getSelection();
  sel.removeAllRanges();
  sel.addRange(range);
  document.execCommand('copy');
  sel.removeAllRanges();
  btn.style.display = '';
  themeBtn.style.display = '';
  btn.textContent = 'Copied!';
  btn.style.background = '#333';
  setTimeout(() => {
    btn.textContent = "I've read it, copy now";
    btn.style.background = '#1a8917';
  }, 2000);
}

async function copyFeatureImage() {
  const img = document.getElementById('feature-image');
  if (!img) return alert('No feature image found.');
  try {
    const response = await fetch(img.src);
    const blob = await response.blob();
    await navigator.clipboard.write([new ClipboardItem({ [blob.type]: blob })]);
    alert('Image copied to clipboard!');
  } catch (err) {
    console.error(err);
    alert('Failed to copy image. Try downloading instead.');
  }
}

function downloadFeatureImage() {
  const img = document.getElementById('feature-image');
  if (!img) return alert('No feature image found.');
  const a = document.createElement('a');
  a.href = img.src;
  a.download = 'feature-image.png';
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
}
</script>

</body>
</html>
```

## Element Mapping

Use only these HTML elements — they map cleanly to Medium's editor:

| Content type | HTML element | Notes |
|---|---|---|
| Title | `<h1>` | One per article, first element in body |
| Subtitle | `<p><strong>...</strong></p>` | Immediately after h1 |
| Section heading | `<h2>` | Numbered sections encouraged (e.g. "1. The Problem") |
| Subsection heading | `<h3>` | Use sparingly |
| Body text | `<p>` | One thought per paragraph |
| Bold | `<strong>` | |
| Italic | `<em>` | |
| Inline code | `<code>` | |
| Code block | `<pre><code>...</code></pre>` | No language class needed — Medium strips them |
| Bulleted list | `<ul><li>` | |
| Numbered list | `<ol><li>` | |
| Blockquote / callout | `<blockquote><p>...</p></blockquote>` | Prefix with emoji for visual tone: 💡 insight, ⚠️ warning, 📝 note |
| Section divider | `<hr>` | Between major sections |
| Link | `<a href="...">` | |
| Feature Image | `<div>` | Output right after the subtitle: `<div class="feature-image-container"><img id="feature-image" src="..." alt="..."><div class="image-actions"><button onclick="copyFeatureImage()">Copy Image to Clipboard</button><button onclick="downloadFeatureImage()">Download Image</button></div></div>` |

### Elements to AVOID

- `<table>` — Medium renders tables poorly. Convert to `<ul>` lists with bold labels instead.
- `<img>` — Outside the feature image section. Medium re-hosts images on paste, but we provide the feature image inside the page with a copy/download button for convenience.
- CSS classes or IDs on content elements — Medium strips them (except for the feature image UI).
- `<div>` wrappers around content — use semantic elements only (except for the feature image container).

## Writing Style

- **Conversational, first-person tone.** Write like explaining to a smart colleague, not a textbook.
- **Short paragraphs.** 2-4 sentences max. Medium readers scan.
- **Show, don't tell.** Prefer a 3-line code snippet over a paragraph of explanation.
- Use `<hr>` between every major section for visual breathing room.
- Use contrast ("Use X, not Y") to make points stick.

## File Naming

Name the file with a slug derived from the title:

```
my-article-title.html
```

Lowercase, hyphens, no spaces. Place it alongside any companion `.md` file if one exists.

## After Writing

Once the HTML file is created, **open it in the browser for review** using:

```bash
open <path-to-file>.html
```

This lets the user read the article in its final rendered form before copying into Medium.
