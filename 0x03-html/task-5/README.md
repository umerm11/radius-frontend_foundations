# Task 5 README

## 1. Problems in broken.html
1. Mismatched `<label>`/id: Breaks screen-reader labels and label clicks; matched for to exact id values.
2. Clickable `<div>/<span>`: Not natively focusable or accessible as controls; replaced with `<button>` or `<a href="...">`.
3. Missing/wrong alt: Informative images need alt text and decorative ones need alt=""; updated all images.
4. Unclosed tags & misplaced attributes: Breaks HTML parsing and structure; closed `<section>` tags and moved scope to `<th>`.
5. Missing skip link & vague links: Slows keyboard navigation and blurs link meaning; added a skip link to #main-content and clear link text.

## 2. Keyboard Test Notes
* Tested all four pages with Tab, Shift+Tab, Enter, Space, and arrow keys.
* Confirmed the skip link focuses #main-content first and all controls/links work by keyboard.

## 3. Tool vs. Human Judgment
* Tool found: W3C validator caught unclosed tags, misplaced scope, and mismatched for/id attributes.
* Human judged: Whether link text, labels, and alt descriptions make clear sense in context.

## 4. ARIA Notes
* "No ARIA is better than bad ARIA": Native HTML already has built-in roles/behavior; bad or extra ARIA misleads assistive tech.
* **Why avoid aria-expanded on non-expanding buttons:** It claims a section/menu can expand or collapse when nothing opens.