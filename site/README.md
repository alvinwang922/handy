# Handy pitch page

**Live:** https://claude.ai/artifact/1TTpQgPuEfPM9jMQGxiAqn

A one-page pitch built from the October 11, 2026 live run:
- **Hero:** the quote call replayed over a canvas "voice field", with an optional read-aloud from the browser's built-in voices.
- **Story:** the six steps scroll beside the app's own thread.
- **Proof sections:** the 108 → 0 minutes scene, the timed race, the Keewano ranking, and the real screenshots in `img/`.

Motion uses GSAP 3.13 (ScrollTrigger, SplitText) from cdnjs. With reduced motion, the page is complete and static.

The page is published as a Claude artifact, owned by @hjun-escape's claude.ai account. The host wraps the file in the document skeleton (doctype, `<head>`, `<body>`), so `index.html` starts at `<title>`. To change the live page, edit `index.html` and republish it to the same URL, so the link stays the same.
