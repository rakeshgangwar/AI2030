---
description: Check manuscript word count and statistics
agent: build
---

Generate a word count report for the manuscript.

Analyze all files in `manuscript/chapters/`

Report:
1. **Total Word Count**
   - Current total
   - Target (from `metadata/book-info.yaml`)
   - Percentage complete

2. **Chapter Breakdown**
   | Chapter | Title | Words | Status |
   |---------|-------|-------|--------|
   | 1 | ... | X,XXX | Complete |

3. **Statistics**
   - Average chapter length
   - Shortest chapter
   - Longest chapter
   - Estimated page count (250 words/page)
   - Estimated reading time

4. **Progress Tracking**
   - Chapters written vs planned
   - Daily/weekly writing targets to meet goal

5. **Quality Indicators**
   - Chapters needing expansion (under 2,000 words)
   - Chapters potentially too long (over 6,000 words)
   - Missing chapters based on outline

Run: `!find manuscript/chapters -name "*.md" -exec wc -w {} +`
