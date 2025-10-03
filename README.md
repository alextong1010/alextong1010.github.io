# Alex's Personal Website

A modern, minimalist personal website built with HTML, CSS, and vanilla JavaScript.

## 🚀 Getting Started

### Running a Local Development Server

Since this site loads markdown files dynamically, you need to run a local server (not just open `index.html` directly).

**Option 1: Python (recommended)**
```bash
# Python 3
python3 -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Then open `http://localhost:8000` in your browser.

## 📝 Creating New Essays

### Step 1: Create the Markdown File
Create a new `.md` file in `src/writings/`:
```bash
touch src/writings/your-essay-name.md
```

Write your essay content in markdown:
```markdown
This is the opening paragraph.

## A Section Heading

More content here. You can use **bold**, *italic*, lists, and more.

- Point one
- Point two

Another paragraph with a [link](https://example.com).
```

### Step 2: Create the HTML Template
Create a new `.html` file in `src/writings/`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Essay Title - alex's eudaimonia</title>
    <link rel="icon" type="image/x-icon" href="../../public/favicon.ico">
    <link rel="stylesheet" href="../styles.css">
    <link rel="stylesheet" href="../pages.css">
    <script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
</head>
<body>
    <a href="/" class="logo">
        <img src="../../public/bongo.gif" alt="Home" class="logo-image">
    </a>
    
    <div class="container">
        <main class="page-content">
            <article class="essay-content">
                <h1 class="page-title">Your Essay Title</h1>
                
                <div class="essay-meta">
                    <time>Month Day, Year</time>
                </div>
                
                <div id="essay-body" class="essay-body">
                    <p class="loading">Loading essay...</p>
                </div>
            </article>
            
            <nav class="page-nav">
                <a href="../writing.html" class="nav-link">← back to writing</a>
            </nav>
        </main>
    </div>

    <script>
        async function loadEssay() {
            try {
                const response = await fetch('your-essay-name.md');
                const markdownText = await response.text();
                
                marked.setOptions({
                    breaks: true,
                    gfm: true
                });
                
                const htmlContent = marked.parse(markdownText);
                document.getElementById('essay-body').innerHTML = htmlContent;
            } catch (error) {
                console.error('Error loading essay:', error);
                document.getElementById('essay-body').innerHTML = 
                    '<p style="color: #cc0000;">Error loading essay content.</p>';
            }
        }
        document.addEventListener('DOMContentLoaded', loadEssay);
    </script>
</body>
</html>
```

### Step 3: Add to Writing Page
Edit `src/writing.html` and add your essay to the list:

```html
<article class="post-item">
    <div class="post-date">2025-10-03</div>
    <h3><a href="writings/your-essay-name.html" class="post-title">Your Essay Title</a></h3>
    <p class="post-excerpt">A brief description of your essay.</p>
</article>
```

### Step 4: Test
Start your dev server and navigate to your essay to make sure it loads correctly.

## 📁 Project Structure

```
├── index.html              # Homepage
├── src/
│   ├── styles.css          # Homepage styles
│   ├── pages.css           # Styles for all other pages
│   ├── contact.html        # Contact page
│   ├── mnemosyne.html      # Photo gallery
│   ├── research.html       # Research page
│   ├── writing.html        # Writing index
│   ├── coming-soon.html    # Placeholder page
│   ├── writings/           # Individual essays
│   │   ├── *.html         # Essay HTML templates
│   │   └── *.md           # Essay markdown content
│   └── ml-primer/          # ML tutorial series
│       ├── index.html
│       ├── index.md
│       ├── primer.css
│       └── content/
├── public/                 # Images, icons, assets
│   ├── bongo.gif
│   ├── favicon.ico
│   └── ...
└── README.md
```

## 🎨 Style Guide

The site follows a minimalist design philosophy:
- **Colors**: `#1a1a1a` (text), `#4a4a4a` (secondary text), `#666` (muted text), `#999` (metadata)
- **Font sizes**: 0.85rem - 2rem
- **Font weight**: 400 (regular), 500 (medium)
- **Spacing**: Consistent use of 1rem, 1.5rem, 2rem for gaps and margins

## 📝 Markdown Support

Essays support standard markdown syntax:
- **Headings**: `##` for h2, `###` for h3
- **Bold/Italic**: `**bold**`, `*italic*`
- **Links**: `[text](url)`
- **Lists**: `- item` or `1. item`
- **Blockquotes**: `> quote`
- **Code**: `` `inline` `` or triple backticks for blocks

## 🚢 Deployment

This is a static site that can be deployed to:
- **GitHub Pages**: Push to `main` branch, enable Pages in repo settings
- **Netlify**: Drag and drop the folder or connect your repo
- **Vercel**: Import your GitHub repository

No build process required!
