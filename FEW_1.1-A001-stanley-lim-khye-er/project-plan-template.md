# Project plan

Use this plan before and during project week. Keep the notes short, so that you can change them while you build.

## My Portfolio

| Decision | Your plan |
| --- | --- |
| Site purpose | To let employers/users know about my career/skills |
| Audience | Employers/Companies/General Users |
| Five pages or five sections | A mix of both |
| Colors and fonts | Minimalistic - Black, White, Gold & Arial, sans-serif + mix of others|
| Layout method | Bootstrap 5 Grid + Flexbox + Grid method|
| Main responsive change | Navbar Collapse + Multi-colums section will turn into 1 column |

| Page or section | Main content | Asset needed |
| --- | --- | --- |
| 1. Home (Hero) - index.html | Full-screen banner with name and title | background-image.jpeg |
| 2. About Me - index.html | Career transition story + button to "hobbies" page | merged-image.jpeg |
| 3. Experiences - index.html | 3-card overview of career | none |
| 4. Skills/Qualities - index.html | 3x3 responsive grid (9 technical skills) | none |
| 5. Software Experience - aboutSoftware.html | Detailed narrative about job | software.jpeg |
| 6. Tourism Experience - aboutTourism.html | Detailed narrative about job | tourism.jpeg |
| 7. Hobbies & Interests - hobbies.html | Two-column breakdown of personal pastimes | badminton.jpg, fishing.jpg |

## Website of Interest

| Decision | Your plan |
| --- | --- |
| Topic | Discover Malaysia - A guide to Malaysia|
| Site purpose | To introduce travelers to Malaysia's destinations, food, culture & heritage as well as tips |
| Audience | Tourists, first-time visitors to Malaysia|
| Five pages or five sections | Five Sections |
| Colors and fonts | A warm palette - Alabaster, Soft Limestone, Terracotta, Charcoal, Emerald |
| Layout method | Bootstrap 5 Grid + Flexbox + Grid method |
| Main responsive change | Navbar Collapse + Multi-colums section will turn into 1 column |

| Page or section | Main content | Asset needed |
| --- | --- | --- |
| 1. Home (#home) | Hero(Malaysia) introduction | georgetown.jpg |
| 2. Destinations (#destinations) | 2×2 card grid highlighting George Town, Kuala Lumpur, Langkawi, and Kota Kinabalu & Sandakan | penangjetty, kualalumpur, langkawi, kinabalu (jpg) |
| 3. Food (#food) | 4-card showcase of local staples | nasilemak, charkweyteow, roticanai, cendol (jpg) |
| 4. Culture & Heritage (#culture) | Alternating two-column editorial rows covering Penang's Street of Harmony & Batik | harmonystreet.jpeg, batik.jpg |
| 5. Travel Guide (#guide) | Practical logistics & 7-day itinerary & route inquiry form | none |

## Asset list

Write each image, icon, font or other asset that you use from another source.

| Site | File name or asset | Where it came from | Permission or license note | How it is used |
| --- | --- | --- | --- | --- |
| My Portfolio | Bootstrap 5.3.9, background-image.jpeg, badminton.jpg, fishing.jpg, merged-image.jpeg, software.jpeg, tourism.jpeg | getbootstrap.com, unsplash, ai-generated/edited | MIT License, Free-to-use stock license | Responsive grid system, navbar collapse, Full-screen background, Column image, Responsive layout grid, Side-by-side images, flexbox |
| Website of Interest | Bootstrap 5.3.9, batik.jpg, cendol.jpg, charkweyteow.jpg, georgetown.jpg, harmonystreet.jpeg, kinabalu.jpg, kualalumpur.jpg, langkawai.jpg, nasilemak.jpg, penangjetty.jpg, penangtemple.jpg, roticanai.jpg| getbootstrap.com, unsplash, ai-generated/edited| MIT License, Free-to-use stock license| Hero section featured photo, 2x2 card images, 4-column images, Column image, Responsive layout grid, navbar toggle, form controls, flexbox|

Note: .jpg were taken from unsplash while harmonystreet.jpeg was taken from unsplash and merged through AI, software.jpeg and tourism.jpeg were AI generated.

## Problems to check early

| Problem | How you check it | Fix or backup plan |
| --- | --- | --- |
| Broken image paths | Open every HTML page and used inspect (console) to check the path| rename file extensions and checking the path, checked on CSS properties that were set for the images as well|
| Navigation links | Clicked every navbar link as well as buttons, this applies for footer as well| Correct any wrong href filenames  or #id targets|
| Mobile layout | Tested all pages on mobile view via inspect (console) responsive mode| Used bootstrap responsive breakpoints that have flex-box enabled. Used media queries|
| Missing content | Proofread every page from header to footer and left to right, refresh the page and tested every page| Replace placeholder links or targets for the nav link|

## Presentation notes

Keep these notes with your submission. They help you in your presentation. In the presentation, you must also answer questions and do a live code task without AI help.

### My Portfolio

- Purpose of the site: To showcase my career transition from software development and technical support into tourism, and back into software engineering, giving employers and visitors an overview of my background, experiences, skills, and personal interests.
- One design choice: Used minimalist color palette of black and gold and white to show a professional page, Transparent navbar that turns solid when scrolled as personal preference
- The HTML or CSS that I show, and why it gives this result: I will show .skill-qualities-list in custom.css (display: grid; grid-template-columns: repeat(1, minmax(0, 1fr)); switching to repeat(3, minmax(0, 1fr)) at min-width: 768px) alongside .navbar.scrolled + nav.js (window.scrollY > 50). CSS Grid automatically arranges the 9 skill cards into a single stacked column on mobile and a clean 3×3 grid on tablet/desktop, while nav.js toggles .scrolled so the navbar starts transparent over the hero image and becomes a blurred dark bar once you scroll down.

### Website of Interest

- Purpose of the site: To serve as a practical local field guide to Malaysia, introducing travelers to key destinations across Peninsular Malaysia and Borneo, local street and kopitiam foods, everyday cultural traditions, and trip-planning logistics.
- One design choice: Used a warm regional palette to reflect Malaysia climate and Ecology
- The HTML or CSS that I show, and why it gives this result: I will show .destinations-grid in custom.css (grid-template-columns: repeat(2, 1fr) collapsing to 1fr below 767.98px) paired with Bootstrap's responsive food grid (col-12 col-sm-6 col-lg-3). This creates a balanced 2×2 card layout on larger screens that stacks cleanly to 1 column on mobile, steps the food cards from 4 columns down to 2 and 1

### One technical fix

- The site, and the layout or responsive problem: On My Portfolio (hobbies.html), placing two separate photos (badminton.jpg and fishing.jpg) side-by-side inside the two-column hobby cards caused uneven card heights because the two images had different natural aspect ratios (3:2 vs. 4:3), and initially putting the CSS class on the wrapper <div> rather than the <img> made the photos expand outside the card border.
- The code that I changed, and why: In custom.css, I targeted the image directly with .hobby-card-img img { width: 100%; height: 320px; object-fit: cover; display: block; } and removed the redundant inline style attributes on the <img> tags in hobbies.html. Setting a fixed height with object-fit: cover forces both photos to fill the card width and crop neatly to the exact same 320px height without stretching or overflowing.
- How I checked it in the browser, and what I saw: I refreshed hobbies.html in the browser and tested both desktop width and mobile width in Inspect (Console) On desktop, both hobby cards aligned side-by-side with identical image heights and flush borders. On mobile, they stacked cleanly into a single column with no horizontal overflow.
