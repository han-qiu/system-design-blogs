# System Design Learning Blog

A Hugo-based blog for documenting system design concepts and learnings.

## Local Development

### Prerequisites
- Hugo (v0.152.2 or later)
- Git

### Running Locally

```bash
# Start the development server
hugo server -D

# Build the site
hugo
```

The site will be available at `http://localhost:1313/blogs/`

## Writing Blog Posts

### Create a New Post

```bash
hugo new content/posts/your-post-name.md
```

This creates a new markdown file in `content/posts/` with front matter.

### Front Matter Template

```yaml
---
title: "Your Post Title"
date: 2025-12-07T10:00:00-08:00
draft: false
tags: ["system-design", "scalability"]
categories: ["System Design"]
description: "Brief description of your post"
---
```

### Tips for Writing

- Use descriptive titles
- Add relevant tags for categorization
- Include code blocks with syntax highlighting
- Use diagrams (ASCII art or link to images in `/static/images/`)
- Set `draft: false` when ready to publish

## Project Structure

```
.
├── content/           # All content (blog posts, pages)
│   ├── posts/        # Blog posts
│   └── about/        # About page
├── static/           # Static files (images, CSS, JS)
├── themes/           # Hugo themes
│   └── PaperMod/     # Current theme
├── hugo.toml         # Site configuration
└── .github/workflows/ # GitHub Actions for auto-deployment
```

## Deployment

This site uses GitHub Actions to automatically deploy to GitHub Pages when you push to the `main` branch.

### First-Time Setup

1. Create a new repository on GitHub named `blogs`

2. Add the remote and push:
```bash
git add .
git commit -m "Initial commit: Hugo blog setup"
git branch -M main
git remote add origin https://github.com/han-qiu/blogs.git
git push -u origin main
```

3. Enable GitHub Pages:
   - Go to repository Settings → Pages
   - Under "Source", select "GitHub Actions"
   - The site will automatically deploy on push

4. Your site will be available at: `https://han-qiu.github.io/blogs/`

### Subsequent Updates

```bash
# Add your changes
git add .
git commit -m "Add new blog post"
git push

# GitHub Actions will automatically build and deploy
```

## Theme

This blog uses the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme, which is:
- Clean and minimal
- Fast and lightweight
- Great for technical content
- Has built-in code highlighting

To update the theme:
```bash
git submodule update --remote --merge
```

## Customization

Edit `hugo.toml` to customize:
- Site title and description
- Menu items
- Social links
- Theme parameters

## Resources

- [Hugo Documentation](https://gohugo.io/documentation/)
- [PaperMod Theme Docs](https://github.com/adityatelange/hugo-PaperMod/wiki)
- [Markdown Guide](https://www.markdownguide.org/)
