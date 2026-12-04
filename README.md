# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshots

![Desktop App Image](./screenshots/Screenshot%202026-12-04%20105512.png)
![Desktop Hovered Button Image](./screenshots/Screenshot%202026-12-04%20105525.png)
![Desktop Clicked Button](./screenshots/Screenshot%202026-12-04%20105537.png)
![Look at the link, it gets a bit darker when clicked](./screenshots/Screenshot%202026-12-04%20105556.png)
![Mobile Image](./screenshots/Screenshot%202026-12-04%20105622.png)
![100-100-100-100 DevTools Lighthouse Report Full Score!](./screenshots/Screenshot%202026-12-04%20105656.png)
![Lighthouse Report Default Settings](./screenshots/Screenshot%202026-12-04%20105713.png)

### Links

- Solution URL: [GitHub Repo](https://github.com/earthstar71/Frontend-Mentor-Social-Links-Profile-Solutions-Challenge.git)
- Live Site URL: [Vercel Site](https://social-links-profile-main-three-peach.vercel.app/)

## My process

- Set up the HTML correctly and semantically
- Set the typography styles
- Body bg color & other colors
- Centered main using Flexbox
- Added header & improved appearance of main and main > *
- Improved my code to get a better DevTools Lighthouse report

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Vanilla HTML & CSS
- Flexbox
- Workflow optimized both mobile & desktop layouts

### What I learned

The gap property in Flexbox is quite useful, and also, to check if your website is fully WCAG, generate a Lighthouse report from DevTools, in Navigation Mode.

```html
<!-- Improves SEO -->
<meta name="description" content="Social links profile challenge from frontendmentor">
<!-- Target=blank, I'm glad I remembered it as it turned out to be useful -->
<a target="_blank" href="https://www.frontendmentor.io/profile/earthstar71">
      Frontend Mentor
    </a>
```
```css
main {
    display: flex;
    margin: 0 auto;
    justify-content: center;
    flex-direction: column;
    align-items: center;
    gap: 15px;
    max-width: 30rem;
}

.attribution a {
    color: hsl(75, 94%, 57%);
}

.attribution a:active {
    color: hsl(75, 71%, 41%);
}
```

I learnt that the <meta name="description" content="This website is an XYZ, etc. etc. Lorem ipsum"> displays the description you see when you search up a website (shown under the website's link in the search results), as shown here:

![Image of meta description](./screenshots/Screenshot%202026-12-04%20113629.png)

### Continued development

I would like to add a button which switches the color theme from dark mode to light mode in the future, and perhaps add multiple pages to my social links profile website.

### Useful resources

- [PixelsConverter](https://pixelsconverter.com/px-to-rem) - This helped me convert my px measurements to rem. It is quite robust, with an option to change the root font size too, from the default, 16px.
- [MDN Flexbox Gap Property](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/gap) - This website gave me a quick, easy-to-understand overview of the Flexbox Gap property. Really recommend.

### AI Collaboration

I used Google AI Mode to help with increasing my DevTools Lighthouse score. I did not use it to generate any code.

## Author

- Frontend Mentor - [@CSS Box Model](https://www.frontendmentor.io/profile/earthstar71)

## Acknowledgments

[@Rausaf FrontendMentor](https://www.frontendmentor.io/profile/rausaf) helped me in filling in this form, as well as helping me with increasing my Lighthouse report score. Check out their [GitHub profile](https://github.com/rausaf).