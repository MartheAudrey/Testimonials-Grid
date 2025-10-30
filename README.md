# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)


## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![previewTestimonials Grid ](./Screenshot%202025-10-30%20at%2018-10-33%20Frontend%20Mentor%20Testimonials%20Grid%20Challenge.png)

### Links

- Solution URL: [Git repository](https://github.com/MartheAudrey/Testimonials-Grid.git)
- Live Site URL: [Testimonials Grid](https://testimonialsgridlayout.vercel.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

I learned the difference between *place-items* and *place-content*:
 *place-items: center; centers the element itself within its grid cell.
*place-content: center; aligns the entire grid tracks (rows and columns) within the grid container.

To center the grid element (.container) in the viewport, I had to use *place-items:center;* because I have a single element in my grid container. 

```css
main{
    display: grid;
    place-items: center;
}
```

### Continued development

I would like to work more on grid layout.

### Useful resources

- [Chat GPT](https://chatgpt.com/) - This helped me to debug my code and understand why I wasn't able to center my layout with place-content property.

## Author

- Frontend Mentor - [MartheA_19_](https://www.frontendmentor.io/profile/MartheAudrey)

