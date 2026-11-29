# Bootstrap class practice: developer portfolio: my answers

## 1. Which Bootstrap classes controlled the layout of the hero?
The main classes I used were "container-fluid, px-0, g-0 and align-items center", meanwhile I used "col-12, col-lg-6" for both the .hero-media and .hero-copy, this makes it responsive for different devices and will change the layout from side to side by stacking them on top of each other on smaller devices. There are also the "d-grid, d-sm-flex" at .hero-actions which causes the buttons to stack on top of each other when the screen is small and side to side on larger screens

## 2. Which classes changed the layout of the service items at different widths?
The "row, row-cols-1, row-cols-md-3, and col" were responsible for it. Means it stacks the 3 items vertically in 1 column on mobile and switches to side by side on tablet and desktop

## 3. Which values did you check in each progress bar?
I checked the label text (percentage that were given) and used them to create the bootstrap class and aria with the same values. Essentially, the visible `<span>` text. The important .prograss-bar with style="width: xx%". Lastly, the outer accessibility at .progress class.

## 4. Which classes controlled the grid of projects?
The "row, row-cols-1, row-cols-md-2" and the "col" on each project-item. From there it controlled whether it's to be displayed vertically stack on top of each other in 1 column (phone) or 2x2 grid on tablet, desktop.

## 5. Which styles did you keep in `custom.css`, and why?
I kept the image sizing (width, max-height, object-fit: cover) in custom.css because I didn't wanted the desk photo to sctretch while scaling cleanly. Apart from that, I kept the color palette to be a more clean palette instead of using bootstrap colors.

## 6. Which section pattern can you use again in your own portfolio?
A very reusable pattern I will use again in my own portfolio is actually the selected projects 2x2 grid, from there I can even expand it to 3x3 if needed for my own needs. The needs can range from project thumbnails, testimonials or even hobbies. They are able to automatically wrap, align in height and stack neatly across devices.
