# Prompt for Claude

Open this folder in Claude Code, then paste everything below the line.

---

This folder contains my finished personal website. `index.html` is a static page exported from an approved design, and on desktop it is already pixel-identical to that design. Read `BUILD.md` first.

Your job is to **publish it exactly as it is**, not to rebuild or redesign it.

Rules:
1. Do not change the design: no changes to colours, fonts, sizes, spacing, layout, copy, images or animations.
2. Do not rewrite it in a framework (React, Next.js, Tailwind, etc.) and do not add a build step. It's a static site and should stay one.
3. Do not swap the self-hosted fonts in `assets/fonts/` for Google Fonts or any other source.
4. `references/` holds screenshots of how it must look. Use them to check your work, and don't deploy that folder.
5. If you think something should change, ask me first and explain why.

Steps:
1. Run the site locally (for example `python3 -m http.server 8000`) and compare it with `references/desktop-1440.png`, `references/tablet-768.png` and `references/phone-390.png`.
2. Check the browser console is clean and that no request fails.
3. Create a GitHub repository called `fredericomatosferreira-site` and push everything except `references/`.
4. Deploy it to Cloudflare Pages with no framework, no build command and the output directory `/`. Walk me through any steps I need to click myself.
5. Connect my domain `fredericomatosferreira.com` (without www) and redirect `www` to it with a 301.
6. Go through the checklist in section 7 of `BUILD.md` with me on the live site.

When you're done, give me the live URL and a short list of what you checked.
