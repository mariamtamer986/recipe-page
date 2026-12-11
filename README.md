# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

A single recipe page for a simple omelette. It has a desktop card layout and a full-width mobile layout, built with semantic HTML and plain CSS.

### Screenshot

![Screenshot of my recipe page solution](./assets/images/image.png)

### Links

- Solution URL: [Github Repo](https://github.com/mariamtamer986/recipe-page)
- Live Site URL: [Live site URL](https://mariamtamer986.github.io/recipe-page/)

## My process

### Built with

- Semantic HTML5 markup (`<section>`, `<h1>`/`<h2>` hierarchy, lists, `<hr>`, and an accessible `<table>`)
- CSS Flexbox
- CSS pseudo-classes and pseudo-elements (`:first-child`, `:not()`, `::marker`)
- Media queries for the mobile layout
- Google Fonts (Young Serif and Outfit)

### What I learned

**1. Padding gets added on top of `width`.**
My image was set to `width: 90%` with `padding: 48px`, and I couldn't work out why my text wouldn't line up with it. It turned out the padding was being added *on top of* the width, so the image box was actually wider than the card. The same thing happened later with my preparation box (`width: 100%` + padding made it stick out). The cleaner solution was to put the padding on the **container** (the card) instead, so everything inside lines up automatically.

**2. Flexbox defaults matter.**
My prep box only filled half the card, and the reason was `align-items: flex-start` on the card. Removing it brought back the default value, `stretch`, which fixed the problem without changing anything else. Lesson: only add a property if I know what it's doing for me.

**3. A space in a selector means "inside of".**
My ingredient bullets wouldn't change color because I wrote `.sub-title ul li::marker`, but the list wasn't *inside* the heading. It was next to it. Selectors have to match the real structure of the HTML.

**4. `:first-child` describes the element itself.**
This one took me a while! I thought `table:first-child` worked like `table.firstChild()` in JavaScript, returning the table's first child. In CSS it actually means "a table *that is* a first child". Also, "first child" is always relative to the element's **own parent**: every `<th>` was the first child of its own row. What I needed was:

```css
tr:first-child th,
tr:first-child td {
    border-top: 0px;
}
```

**5. Tables have their own rules.**
A `<tr>` can't show a border or use margin by default. The borders belong to the cells, and `border-collapse: collapse` removes the gaps between them. I also learned that a table is the right choice for the nutrition data (it really is tabular data), but it would be bad for accessibility to use tables just for layout.

**6. Media queries wrap normal rules.**
My first media query had a syntax error because I put a property directly inside it with no selector. A media query is like a box that holds ordinary CSS rules:

```css
@media (width <= 745px) {
    body {
        background-color: white;
    }
}
```

I also learned to choose a breakpoint based on where *my* layout starts to look cramped, instead of the exact width of the mobile design.

### Continued development

- Work **mobile-first** on my next project, and add styles for bigger screens with media queries.
- Get more comfortable with `box-sizing` and margin collapsing. They both surprised me more than once.
- Use relative units (`rem`, `%`) more and fixed pixel values less.
- Practice using browser DevTools to inspect the box model before guessing at fixes.

### Useful resources

- [MDN - The box model](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model): helped me understand why padding made my elements wider than expected.
- [MDN - ::marker](https://developer.mozilla.org/en-US/docs/Web/CSS/::marker): showed me how to change the color and size of list bullets without changing the text.
- [MDN - :first-child](https://developer.mozilla.org/en-US/docs/Web/CSS/:first-child) and [:not()](https://developer.mozilla.org/en-US/docs/Web/CSS/:not): for selecting rows in my nutrition table.
- [MDN - border-collapse](https://developer.mozilla.org/en-US/docs/Web/CSS/border-collapse): fixed the gaps between my table borders.
- [MDN - Using media queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries): for building the mobile layout.

### AI Collaboration

I used **Claude** (in VS Code) as a mentor during this project. Instead of writing my code, it explained concepts with analogies, gave me hints step by step, and helped me debug by asking questions about what I expected versus what was happening.

- **What worked well:** Understanding *why* something broke, for example padding adding to width, `:first-child` being relative to the parent, and tables ignoring margins. Getting hints instead of answers meant I had to figure out the final fix myself, which helped things stick.
- **What was harder:** Some concepts took a few rounds of explanation before they clicked, especially `:first-child`.

## Author

- GitHub - [Mariam Tamer](https://github.com/mariamtamer986)
- Frontend Mentor - [@mariamtamer986](https://www.frontendmentor.io/profile/mariamtamer986)
