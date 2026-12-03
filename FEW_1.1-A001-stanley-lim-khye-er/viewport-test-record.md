# Viewport test record

Test both websites before you submit them. In the "Result" column, write what you saw, not only a check mark.

## My Portfolio

| Width | Check | Result |
| --- | --- | --- |
| 390px | Navigation, text, images, section order, sideways scrolling | Navbar collapsed into the hamburger menu with a gold-bordered dropdown; all cards and sections stacked into 1 column with readable text, full-width images, and no horizontal scrolling. |
| 768px | Tablet spacing, repeated items, image sizes | About split into 2 columns, Experiences expanded to 3 cards, and Skills switched to a 3×3 CSS grid; subpages and Hobbies stayed stacked with clean spacing and uniform hobby images. |
| 1200px | Desktop layout, line length, spacing | Full desktop navbar displayed with scroll-triggered dark blur and active gold highlights; all multi-column grids aligned inside containers with comfortable line widths and even section padding.|

| Links that I tested: |
| --- |
| Navbar & Dropdown (all 4 pages): STANLEY. (index.html#home), Home (index.html#home), About (index.html#about), Experiences (index.html#experiences, aboutSoftware.html, aboutTourism.html), and Skills (index.html#skills). |
| Buttons: DISCOVER MORE (#about), HOBBIES & INTERESTS (hobbies.html), and BACK TO PORTFOLIO (index.html#about). |
| Footer (all 4 pages): EMAIL ME (mailto:stanley9199@gmail.com) and LINKEDIN ([linkedin.com/in/stanley-lim-8417361b2/](https://linkedin.com/in/stanley-lim-8417361b2/)). |

| Images that I checked: |
| --- |
| images/background-image.jpeg (hero CSS background) — Loaded at 100vh with dark overlay. |
| images/merged-image.jpeg (index.html) — Loaded; alt="Half & half of tourism and software engineering". |
| images/software.jpeg (aboutSoftware.html) — Loaded; alt="Software developer working on a computer". |
| images/tourism.jpeg (aboutTourism.html) — Loaded; alt="Tourists exploring a scenic travel destination". |
| images/badminton.jpg (hobbies.html) — Loaded; alt="Badminton racket and shuttlecock on court". |
| images/fishing.jpg (hobbies.html) — Loaded; alt="Fishing rod by the water". |

| One fix that I made after the tests: |
| --- |
| Problem: The Badminton and Fishing cards on hobbies.html had uneven heights due to different image aspect ratios, and the footer email link had a .com.com typo |
| .hobby-card-img img { width: 100%; height: 320px; object-fit: cover; display: block; } in custom.css for uniform card image heights, and fixed mailto:stanley9199@gmail.com across all four HTML files. |

## Website of Interest

| Width | Check | Result |
| --- | --- | --- |
| 390px | Navigation, text, images, section order, sideways scrolling | Navbar collapsed into the mobile toggle menu; Destinations, Food, Culture, and Travel Guide stacked cleanly into 1 column with readable text, full-width cropped images, and zero horizontal scrolling. |
| 768px | Tablet spacing, repeated items, image sizes | Destinations switched to the 2×2 CSS Grid, Food stepped up to 2 columns, and Hero, Culture, and Travel Guide displayed side-by-side with balanced spacing (5rem section padding). |
| 1200px | Desktop layout, line length, spacing | Full desktop sticky navbar displayed. Food expanded to 4 cards across, Culture alternated left/right editorial splits, and paragraph widths stayed capped with clean container margins. |

| Links that I tested: |
| --- |
| Sticky Navbar: DISCOVER MALAYSIA (#home), Home (#home), Destinations (#destinations), Food (#food), Culture & Heritage (#culture), and Travel Guide (#guide). |
| Hero Button: See Where to Go (#destinations).|

| Images that I checked: |
| --- |
|images/georgetown.jpg (#home) — Loaded; alt="George Town shophouses and Architecture".|
|images/penangjetty.jpg (#destinations) — Loaded; alt="Weld Quay Clan Jetties in George Town, Penang".|
|images/kualalumpur.jpg (#destinations) — Loaded; alt="Kuala Lumpur skyline and historic street market".|
|images/langkawi.jpg (#destinations) — Loaded; alt="Limestone karst formations in Langkawi".|
|images/kinabalu.jpg (#destinations) — Loaded; alt="Mount Kinabalu peak above the clouds in Sabah".|
|images/nasilemak.jpg (#food) — Loaded; alt="Banana-leaf packet of Nasi Lemak".|
|images/charkweyteow.jpg (#food) — Loaded; alt="Charcoal-fried Char Kway Teow".|
|images/roticanai.jpg (#food) — Loaded; alt="Crispy Roti Canai with dhal and curry".|
|images/cendol.jpg (#food) — Loaded; alt="Bowl of shaved ice Cendol".|
|images/harmonystreet.jpeg (#culture) — Loaded; alt="Street of Harmony temples and mosques in Penang".|
|images/batik.jpg (#culture) — Loaded; alt="Artisan applying hot wax to batik fabric".|

|One fix that I made after the tests:|
|---|
|Problem: At 768px tablet width, .destinations-grid collapsed to 1 column while Bootstrap's col-md-* sections switched to 2 columns because the custom media query used max-width: 768px instead of Bootstrap's 767.98px breakpoint.|
|Change: Updated .destinations-grid in custom.css to @media (max-width: 767.98px) so the 2-column grid aligns cleanly at 768px alongside all other tablet layouts.|
