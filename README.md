<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Matthew Curtis: video, compression and backend" width="100%">
</picture>

I'm a software engineering student at the University of Victoria (co-op, expected 2027). I'm an aspiring video engineer who likes working close to the bytes: codecs, compression and the backends around them. Always up for collaborating on anything video.

[LinkedIn](https://www.linkedin.com/in/matthew-allen-curtis/)

## Video, audio and compression

- **Real-time video codec** (C++): 2D DCT, quantization, P-frames and motion search. Decodes 640×480 at 30 fps with up to 14.8× compression.
- **Still-image codec** (C++): JPEG-inspired, with 4:2:0 chroma subsampling and 8×8 block DCT.
- **ARM speech compression** (C): cut μ-law encoding CPU cycles by 76% on a Cortex-A8 using NEON SIMD.
- **GZIP from scratch** (C++): LZSS, dynamic Huffman coding with package-merge, and all three DEFLATE block types.

## Things I've built

- **[Open Archivist](https://github.com/mattcurts/open-archivist-app)**: turns phone photos of book pages into searchable PDFs on a server you host (React Native, FastAPI, Celery, PostgreSQL).
- **[Math-Dash](https://github.com/mattcurts/math-dash)**: real-time multiplayer math quiz with server-timed scoring (React, TypeScript, Convex).
- **Newspaper archive search**: hybrid keyword and semantic search over 227k+ archival articles, with cited answers (Python, FastAPI, SQLite, Claude API).
- **Clause**: policy version control with real-time co-editing, approvals and a hash-chained history (TypeScript, React, Yjs, PostgreSQL).
- **[chequeReqHelper](https://github.com/mattcurts/chequeReqHelper)**: fills cheque requisition PDFs in bulk from a spreadsheet, entirely in the browser.

## Experience

- **Good Things Consignment**, full stack co-op, 2025: made point-of-sale views 4× more responsive and built AI-drafted item pricing.
- **Canadian Food Inspection Agency**, software co-op, 2023–2024: [37 merged pull requests](https://github.com/virtool/virtool/pulls?q=is%3Apr+author%3Amattcurts+is%3Amerged) to [virtool](https://github.com/virtool/virtool), including work on its MongoDB to SQL migration.

## Toolbox

| | |
|---|---|
| **Languages** | C++, C (ARM NEON), Python, TypeScript, JavaScript, SQL |
| **Video and audio** | DCT, motion vectors, YCbCr, bit-level I/O, FFmpeg, OpenCV |
| **Frameworks** | FastAPI, React, React Native (Expo), Express, AngularJS, Ionic, Celery, Convex, Yjs |
| **Data** | PostgreSQL, SQLite (FTS5, sqlite-vec), MongoDB, Redis, Cloudflare R2 |
| **Tools** | Linux, Docker, Git, Make, pytest, Playwright, Fly.io, Claude API |
