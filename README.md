# ConvertToHandwritten (CTHW)

**A bilingual web app that turns typed text into handwritten pages for print or realistic notebook photos.**

[Try the live editor](https://converttohandwritten.com/app) · [Visit the website](https://converttohandwritten.com/) · [See screenshots](#screenshots)

![ConvertToHandwritten case study cover with a handwritten notebook page from the live site](assets/cover.png)

## My role

I'm **Gasser Hafez**, the project owner and developer behind ConvertToHandwritten. I worked on the editor, handwriting and notebook rendering, the export pipeline, accounts, payments, and production deployment. I used AI coding assistance during implementation and debugging, and used image generation to create notebook backgrounds that were then calibrated for the renderer. The application source is private.

## Screenshots

![The live desktop editor with typed text, a notebook preview, and writing controls](assets/editor.png)

*The desktop editor puts typed text and the notebook output side by side.*

| Photo preview | Flat paper settings |
| --- | --- |
| [![Instant notebook conversion preview](assets/desktop-preview.png)](assets/desktop-preview.png) | [![Editor with ruled, grid, and blank print layouts](assets/paper-settings.png)](assets/paper-settings.png) |

| Mobile preview | Notebook detail |
| --- | --- |
| <a href="assets/mobile-preview.png"><img src="assets/mobile-preview.png" width="270" alt="English conversion interface on mobile"></a> | <a href="assets/notebook-result.png"><img src="assets/notebook-result.png" width="360" alt="Handwritten text following ruled lines on a notebook photograph"></a> |

[View the full homepage screenshot](assets/homepage.png)

## The engineering challenges

### Make Arabic and English work on the same page

The renderer measures and wraps content, paginates it, and follows the paragraph's writing direction. English words and numbers retain their reading order inside Arabic text. Natural variation in position, angle, scale, and ink is seeded so the layout can be reproduced. Variation for connected writing is applied at the word level to preserve joins. The project also includes an original Arabic/Latin typeface, **CTHW Hand**, with OpenType joining forms and contextual alternates. We used Python, FontTools, and HarfBuzz to build and check the typeface, including regression checks on glyphs and advance widths.

### Place ink on a curved notebook page

We built a workflow to mark the usable writing area, detect ruled lines, and calibrate left and right pages independently. The renderer maps the ink to the paper and follows the curved rules near the binding. Foreground masks place fingers over the writing where a hand covers the page. A document can alternate page sides, and each side has its own writing geometry. For print, the same layout engine renders onto a flat page with configurable ruling, paper texture, and shading.

### Keep previews responsive and exports reproducible

The app shares layout and drawing logic between the browser's Canvas preview and a Node.js renderer. The preview batches slider changes per animation frame, uses a smaller canvas, and renders thumbnails during idle time. Full-resolution exports run in an isolated process. The app supports PNG, JPG, PDF, a multi-page ZIP, and an editable page pack. That pack contains a composition preview, aligned transparent PNGs, and a named Photoshop PSD whose handwriting remains editable as pixel layers. In a recorded 1200 × 1600 export check, the PNG stack and the 21-layer PSD composite both matched the preview pixel for pixel.

### Turn the editor into an operated product

The web app uses Supabase Auth and Postgres for accounts, cloud documents, usage, and plans. The editor saves locally and syncs signed-in work, with conflict handling for edits from multiple tabs. The server enforces export allowances and plan access. We built a manual payment review flow for Egyptian payment methods and an owner dashboard for plan management, referral tracking, trial approval, and export diagnostics. Deployment uses Docker and Railway, with GitHub Actions for CI and encrypted backup automation. The bilingual public pages include canonical URLs, language alternates, a sitemap, and structured metadata.

## How the project evolved

1. **Prototype the editor and renderer.** Get typed text onto a paginated canvas and build the first preview and export flow.
2. **Develop the bilingual experience.** Add Arabic RTL editing, English localization, mixed-script rendering, custom font upload, and the proprietary CTHW Hand typeface.
3. **Make the result look handwritten.** Iterate on ink pressure, placement, paper, and realistic notebook scenes. Calibrate each scene and use test documents to check alignment across page sides and zoom levels.
4. **Build the product around the engine.** Add sign-in, document sync, export limits, payment review, and admin operations. Cover permissions, retries, and concurrent saves with regression tests.
5. **Deploy and verify.** Build and test in CI, deploy the container, then check the live desktop and mobile conversion path and bilingual page metadata.

## Stack and verification

| Area | Tools |
| --- | --- |
| Web UI and rendering | HTML, CSS, JavaScript, Canvas 2D, IndexedDB, esbuild |
| Backend and export | Node.js, `@napi-rs/canvas`, `ag-psd`, `fflate` |
| Data and accounts | Supabase Auth, PostgreSQL, SQL migrations |
| Typeface and image workflow | Python, FontTools, HarfBuzz, OpenType, generated notebook backgrounds, calibrated masks |
| Tests and operations | Node test runner, Happy DOM, PGlite, Chrome browser checks, GitHub Actions, Docker, Railway |

The regression suite covers mixed-script layout, pagination, render determinism, page calibration, export layers, document sync, and API permissions. The recorded production browser checks used sample text in Arabic and English at desktop and mobile sizes and checked conversion, clearing the preview, and carrying the text into the editor.

The app bundles third-party fonts under their respective licenses. [Font and asset credits](https://converttohandwritten.com/credits)
