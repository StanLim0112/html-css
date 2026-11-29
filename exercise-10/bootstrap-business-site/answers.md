# Bootstrap class practice: business site: my answers

## 1. Which Bootstrap classes did you use for the navbar?
For the main layout itself, I used "navbar, navbar-expand-lg, and container" itself. As for the brand and the toggler I used "d-inline-flex, align-items-center, navbar-toggler, navbar-toggler-icon". Lastly for the main function I used "collapse, navbar-collapse, navbar-nav, nav-item, nav-link". These are the main one I stated here that will functionally produce my navbar results, there are still others that are only used for styling/color/padding and stuff.

## 2. Which value on the navbar button points to the menu?
The data-bs-target="#siteMenu" which targets to the container that is collapsible (`<div id="siteMenu">`)

## 3. Which grid classes changed the layout of the hero?
The grid classes that is responsible for the layout is "container, row, align-items-center, col-12 (full width), col-lg-6 (half). col-12 stacks the content up and down while col-lg-6 places them side by side.

## 4. Which classes controlled the layout of the service cards?
The service cards were controlled by the grid & column classes, they are "row, row-cols-1, row-cols-md-3, g-4 and col itself"
While the card sizing and spacing I used "h-100 and p-4"

## 5. Which styles did you keep in `custom.css`, and why?
I kept the color palette, typography and borders in the custom css. Apart from that I also kept the max-height of the images in the custom.css. Keeping these in custom.css avoids fighting bootstrap default styling and only allows bootstrap to control the grid and layouts stuff

## 6. Which section of the page was the easiest to plan with Bootstrap classes?
Essentially the easiest one was the one with the shortest content which is the footer section, since it only uses simple classes like "d-flex, flex-column, flex-md-row, justify-content-between, align-items-md-center and gap-2" This is to change the layout on phone to be different than tablet or desktop.

## 7. Which section needed the most tests and checks?
The section that gave me the most trouble was actually the clients section, I couldn't locate which part I should add the nested grid at (row>column) for it to be responsive to different devices sizing. So this part I had to kept testing and checking.

## 8. Which class made the navbar change between the desktop behavior and the mobile behavior?
The navbar-expand-lg at the `<nav>` element was the one that is responsible for the sizing of the navbar between the desktop and mobile behaviour.
