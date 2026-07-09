# Homework. Module 4. Decorative Effects & Animation

## Project Requirements

1. Create a repository named `goit-markup-hw-04` (you may use the provided Template repository).
2. Clone the repository and copy the files from the previous homework if you did not create it from the Template.
3. Add the HTML markup and CSS styling for icons and decorative effects according to the Homework #4 design.
4. Use **IcoMoon** to generate the SVG sprite.
5. Set up GitHub Pages and add the link to the live page in the **About** section of the GitHub repository.
6. After pushing your changes, wait approximately **5 minutes** before submitting your work for review to allow GitHub Pages to finish deploying the latest version.

---

## Background Images

* [x] - Export the background image for the **Hero** section from the design.
* [x] - Optimize the image and place it in the `images` directory.
* [x] - Apply the image as the Hero section background using the `background-image` property.
* [x] - Add a semi-transparent gradient overlay to match the design using:

```css
rgba(46, 47, 66, 0.7)
```

---

## SVG Icons

* [x] - Export all icons used in the design.
* [x] - Ensure each exported file contains only the icon without any background.
* [x] - Specify the `width` and `height` attributes for every icon in HTML.
* [x] - Create an SVG sprite using **IcoMoon**.
* [x] - Optimize the generated sprite using **SVGOMG**.
* [x] - Rename the optimized sprite to `icons.svg` and place it in the `images` directory.
* [x] - Remove all hardcoded `fill` attributes from the SVG symbols before using the sprite.

---

## Pseudo-elements

* [x] - The active navigation link has a different text color and an underline implemented with the `::after` pseudo-element, matching the design.

---

## Positioning & CSS Transitions

* [x] - Add transitions for every property that changes on `:hover` or `:focus`.
* [x] - Define the `transition` property on the base element state, not on the hover or focus state.
* [x] - Explicitly specify animated properties using `transition-property`.
* [x] - Implement the overlay with descriptive text on **Our Portfolio** cards so that it appears when hovering anywhere over the card.

---

## Project Requirements

* [x] - The project root contains an `images` directory with all image assets.
* [x] - All SVG icons are combined into a single `icons.svg` sprite located in the `images` directory.
* [x] - The project root contains a `css` directory with all stylesheet files.
* [x] - All styles are written in their corresponding CSS files inside the `css` directory and are properly connected.
* [x] - File names do not contain Cyrillic characters or spaces. Only English letters, numbers, and words are used.
* [x] - Source code is formatted using `Prettier`.
* [x] - All images and text content are taken directly from the provided design mockup.
* [x] - The project uses the minified version of [`modern-normalize`](https://cdnjs.cloudflare.com/ajax/libs/modern-normalize/3.0.1/modern-normalize.min.css).
* [x] - The code follows the provided [coding guidelines](https://codeguide.co/).

---

## HTML Requirements

* [x] - All icons are implemented using SVG graphics.
* [x] - SVG icons are exported correctly by selecting the **group**, not the individual vector paths.
* [x] - All icons from the SVG sprite are embedded using the `<svg>` and `<use>` elements.
* [x] - Every SVG icon explicitly defines `width` and `height` attributes.
* [x] - The `fill` property is applied directly to the `<svg>` element.
* [x] - Icons are added to the **Our Features** section.
* [x] - Social media icons are added to the **Our Team** section.
* [x] - Social media icons are added to the footer.
* [x] - All elements from the design are fully implemented in HTML.
* [x] - HTML tags are used according to their semantic meaning.

---

## Styling Requirements

* [x] - The large Hero image is implemented as a background image with a layered gradient overlay.
* [x] - The Hero background image does not scale beyond its original width of **1440px**.
* [x] - Cards in the **Our Team** section have a permanent box-shadow.
* [x] - Cards in the **Our Portfolio** section display a box-shadow when hovered anywhere over the card.
* [x] - Icons transition to their active color on hover and focus where specified by the design.
* [x] - All hover and focus effects (color, background-color, box-shadow, etc.) use transitions with:
  * Duration: **250ms**
  * Timing function: `cubic-bezier(0.4, 0, 0.2, 1)`
* [x] - Animated properties are specified explicitly. The value `transition: all` is not used anywhere.
* [x] - The active navigation link underline is implemented using the `::after` pseudo-element.
* [x] - The text overlay on **Our Portfolio** cards appears when hovering anywhere over the card.
* [x] - The blue overlay in **Our Portfolio** cards slides up from the bottom.
* [x] - Decorative pseudo-elements use an empty `content` property and do not contain text.
* [x] - The footer contains two separate content blocks inside the main container:
  1. Logo and description.
  2. Social media heading and icon list.
* [x] - The spacing between these footer blocks is created using horizontal margins rather than the `gap` property.
