# Frontend Mentor - NFT preview card component solution

This is my solution to the [NFT preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/nft-preview-card-component-SbdUL_w0U). Frontend Mentor challenges help improve front-end development skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [What tripped me up](#what-tripped-me-up)
  - [Continued development](#continued-development)
  - [AI collaboration](#ai-collaboration)
- [Author](#author)

## Overview

A responsive NFT preview card displaying an artwork, its price, remaining time, and creator information. The card includes interactive hover and focus states on the artwork and links.

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size.
- See hover and focus states for interactive elements.
- View the NFT artwork, price, remaining time, and creator information.

### Screenshot

![NFT preview card component](./screenshot.jpg)

### Links

- Repository URL: [GitHub Repository](https://github.com/UmutYuca/nft-preview-card-component)
- Live Site URL: [Live Demo](https://nft-preview-card-component-theta-wine.vercel.app/)

## My process

I started by building the HTML structure and then moved on to styling the card with CSS. I used CSS Grid to center the card within the page and Flexbox to align the price, remaining time, and creator information. I also used CSS custom properties to manage the color palette and keep the styles consistent.

### Built with

- Semantic HTML5 markup
- CSS custom properties for the color palette
- CSS Grid for page layout and alignment
- Flexbox for content alignment
- CSS positioning for the image overlay
- Hover and focus-visible states
- Relative units (`rem`) for sizing and spacing
- Outfit font

### What I learned

**Working with CSS positioning**

I practiced using `position: relative` and `position: absolute` to place an overlay on top of the NFT artwork. I also learned how `inset: 0` can make an absolutely positioned element fill its containing block.

**Creating interactive states**

I learned how to combine `:hover` and `:focus-visible` to provide visual feedback for both mouse and keyboard users. I also gained a better understanding of how CSS selectors target elements based on their relationships.

**Working with Flexbox and Grid**

I practiced using CSS Grid to center the card on the page and Flexbox to align elements within the card. This helped me better understand when to use each layout method.

### What tripped me up

**Positioning the image overlay and handling hover states.**

One of the challenges was placing the overlay correctly on top of the artwork and making it appear when hovering over the image. Understanding the relationship between the parent and child elements, along with CSS positioning and selectors, helped me solve this.

### Continued development

- Improve my understanding of CSS positioning and stacking contexts.
- Become more confident with CSS selectors and pseudo-classes.
- Keep improving my CSS Grid and Flexbox skills.
- Practice building accessible interactive states.

### AI collaboration

I used ChatGPT as a learning partner to understand CSS concepts, discuss layout decisions and review parts of my code. Rather than relying on complete solutions, I focused on understanding the reasoning behind different approaches.

## Author

- Frontend Mentor - [@UmutYuca](https://www.frontendmentor.io/profile/UmutYuca)
- GitHub - [@UmutYuca](https://github.com/UmutYuca)
