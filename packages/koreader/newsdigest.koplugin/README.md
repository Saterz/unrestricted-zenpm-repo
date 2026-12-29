# newsdigest.koplugin

Pure-Lua streaming broadsheet EPUB compiler for KOReader that turns clipped .html, .htm, .md, and .txt articles in <home>/NewsInbox/ into E-Ink daily digest .epub issues with zero external binaries or Python dependencies.

## Features
- **Multi-Format Parser:** Cleans HTML (<title>, strips <script>/<style>/<nav>/<footer>), Markdown, and TXT files into valid XHTML 1.1 with word counts and reading-time estimates.
- **Streaming OCF EPUB Compiler:** Writes uncompressed mimetype, rontpage.xhtml, 	oc.ncx, content.opf, #000000 E-Ink style.css, and rticle_XX.xhtml one file at a time for minimal RAM usage.
- **Auto-Archive & Instant Open:** Moves processed source files to NewsInbox/archived/ and prompts to open the new issue immediately.

## Installation
1. Copy _meta.lua and main.lua into koreader/plugins/newsdigest.koplugin/.
2. Restart KOReader, drop clipped articles into <home>/NewsInbox/, and run **Tools -> NewsDigest Broadsheet -> Compile New Issue From NewsInbox**.

Made by **Vijay Prakash** (@thevijayprakash).
