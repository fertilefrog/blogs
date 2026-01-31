# CLAUDE.md - AI Assistant Guide for Blogs Repository

This document provides guidance for AI assistants working with this codebase.

## Project Overview

This is a **blogs** repository for managing and publishing blog content.

## Repository Structure

```
blogs/
├── CLAUDE.md          # This file - AI assistant guidance
├── posts/             # Blog post content (markdown files)
├── drafts/            # Work-in-progress posts
├── assets/            # Images and media for posts
└── templates/         # Post templates and boilerplate
```

## Content Conventions

### Blog Post Format

Blog posts should be written in Markdown with YAML frontmatter:

```markdown
---
title: "Post Title"
date: YYYY-MM-DD
author: "Author Name"
tags: [tag1, tag2]
draft: false
---

Post content here...
```

### File Naming

- Use kebab-case for filenames: `my-blog-post.md`
- Include date prefix for published posts: `2026-01-31-my-blog-post.md`
- Drafts do not require date prefix

### Writing Style

- Use clear, concise language
- Include code blocks with language specifiers when showing code
- Add alt text to all images for accessibility
- Keep paragraphs focused and scannable

## Development Workflow

### Creating New Posts

1. Create a new markdown file in `drafts/` directory
2. Add required frontmatter (title, date, author, tags)
3. Write content following the style conventions
4. Move to `posts/` directory when ready to publish

### Editing Existing Posts

1. Make changes directly to the post file
2. Update the `date` field if significant changes are made
3. Commit with a descriptive message

## Git Conventions

### Branch Naming

- Feature branches: `feature/description`
- Content updates: `content/post-name`
- Fixes: `fix/description`

### Commit Messages

- Use present tense: "Add new post about X"
- Keep subject line under 50 characters
- Include body for complex changes

Examples:
```
Add new post about getting started with Python
Update formatting in architecture overview post
Fix broken image link in tutorial post
```

## AI Assistant Guidelines

### When Creating Content

- Follow the established frontmatter format
- Use appropriate tags from existing posts when possible
- Ensure all links are valid
- Add descriptive alt text to images

### When Editing Content

- Preserve the original author's voice and style
- Do not remove existing frontmatter fields
- Make minimal necessary changes
- Document significant edits in commit messages

### Code Examples in Posts

- Always specify the language in code blocks
- Ensure code examples are complete and runnable
- Include comments for complex logic
- Test code snippets when possible

## Quick Reference

| Task | Location | Notes |
|------|----------|-------|
| New draft | `drafts/` | No date prefix needed |
| Published post | `posts/` | Include date prefix |
| Images | `assets/` | Use descriptive filenames |
| Templates | `templates/` | Reusable post structures |

## Getting Help

For questions about this repository or its conventions, refer to this document first. When in doubt, maintain consistency with existing content patterns.
