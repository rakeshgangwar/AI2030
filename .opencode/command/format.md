---
description: Format manuscript for publication output
agent: formatter
---

Format manuscript for: $ARGUMENTS

Supported formats: epub, pdf, print, html, all

Steps:
1. Compile all chapters from `manuscript/chapters/` in order
2. Include front matter from `manuscript/front-matter/`
3. Include back matter from `manuscript/back-matter/`
4. Apply appropriate formatting for target format
5. Generate output in `output/[format]/`

Pre-formatting checks:
- Verify all chapters present
- Check for TODO markers
- Validate markdown formatting
- Confirm metadata is complete

For EPUB:
- Generate table of contents
- Apply CSS styling
- Include cover image if available
- Embed metadata

For PDF/Print:
- Apply print-ready formatting
- Calculate spine width if needed
- Set proper margins and gutters
- Handle page breaks appropriately

For HTML:
- Create standalone readable file
- Apply web-friendly styling
- Include navigation

After formatting:
- Report word count and page estimate
- List any issues found
- Provide quality checklist
