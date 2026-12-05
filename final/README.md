# Project: The Beginner's Guide to Musical Instruments

## Description

I want to create a website for people who are interested in learning about musical instruments but are not sure where to start. The site will introduce different types of instruments and share helpful tips for beginners who want to choose their first instrument.

## Key Facts/Inspiration

1. Yamaha's Musical Instrument Guide helped me learn about different instrument groups, such as strings, percussion, keyboards, brass, and woodwinds.
2. Fender's beginner guitar guide explains that choosing a guitar depends on the kind of music someone likes, the guitar's size and weight, and how comfortable it feels to play.
3. Sweetwater's electric guitar buying guide discusses different guitar body styles and how they can affect the instrument's sound and feel.

## Research Websites

- Yamaha Musical Instrument Guide: https://www.yamaha.com/en/musical_instrument_guide/
- Fender Beginner Guitar Guide: https://www.fender.com/articles/setup/best-guitar-for-beginners
- Sweetwater Electric Guitar Buying Guide: https://www.sweetwater.com/insync/electric-guitar-buying-guide/

## Page 1: Home

### Discover the World of Musical Instruments

Have you ever wanted to play a musical instrument but didn't know which one to choose? This website is here to help you explore different instruments and find a good starting point.

Musical instruments come in many shapes and sizes. Some create sound through strings, while others use air, keys, or percussion. Each instrument has its own sound and playing style.

You don't need to be an expert to begin learning music. Start with something you enjoy, practice regularly, and have fun along the way.

**Popular Instrument Families:**

- String instruments: Guitar, violin, and cello
- Percussion instruments: Drums and tambourine
- Keyboard instruments: Piano and electronic keyboard
- Wind instruments: Flute, trumpet, and saxophone

## Page 2: Choosing Your First Instrument

### Find the Instrument That Fits You

Choosing your first instrument can feel confusing because there are so many options. A good place to start is by thinking about the music you enjoy and the sounds you would like to create.

For example, a guitar may be a good choice if you enjoy rock, pop, or acoustic music. If you prefer melodies and keyboard sounds, you might want to try a piano. It is also important to choose an instrument that feels comfortable to hold and practice.

Take your time exploring different options. You can visit a music store, watch demonstrations, or ask a music teacher for advice before making your decision.

**Tips for Beginners:**

- Choose an instrument that matches your musical interests.
- Consider its size, weight, and comfort.
- Set aside a little time for regular practice.
- Try different instruments before deciding when possible.

## Week 4: Design & Layout

### Color Palette

The website will use three main colors:

- **Primary:** #1F3A5F (Navy Blue)
- **Accent:** #2A9D8F (Teal)
- **Text/Background:** #F4F1EA (Cream)

I chose navy blue because it gives the website a calm and professional appearance. Teal adds a fresh and creative touch, while cream provides a warm, light background that makes the content easier to read. Together, these colors create a consistent design that fits a website about exploring musical instruments.

### Typography

- **Headings Font Stack:** Georgia, serif
- **Body Font Stack:** Georgia, serif

I chose Georgia with a serif fallback for both headings and body text. This font stack provides a consistent appearance throughout the website and helps keep the text readable.

### Alignment

- Main page headings will be centered.
- Navigation links will be centered.
- Other content will remain easy to read and organized.

### Design Goals

The goal is to maintain a consistent appearance across the Home page, Choosing Your First Instrument page, and Design Palette page. The same colors, typography, alignment, and footer styling will be used throughout the website.

## Week 5: Accessibility & Layout

### Using REM Units Instead of Pixels

In Week 5, I updated the font sizes from pixels to REM units. REM units are relative to the root font size, which makes text more flexible than fixed pixel values. This helps users who adjust their browser's default font size because the website text can scale accordingly. It also makes the website easier to maintain because font sizes can be adjusted consistently.

I used a body font size of 1.125rem and set the main heading to 2.5rem. I also added line-height values to improve readability and provide more space between lines of text.

### Understanding Margin and Padding

The CSS Box Model helped me understand how spacing works around website elements. Padding creates space inside an element, between its content and border. Margin creates space outside an element, separating it from other elements.

I used padding inside the CTA box to give its text and button enough room. I added margin to position the CTA box and create space between sections. I also used a border to make the callout area stand out from the rest of the page.

### CTA Box and Button Styling

I added a call-to-action box to the Home page to encourage visitors to explore the guide for choosing their first instrument. The box uses the website's teal accent color, a navy border, centered text, and padding for comfortable spacing.

The CTA link is styled to look like a button using a navy background, white text, and padding. I removed the default underline and added a hover effect so visitors can see a visual change when they move their mouse over the button.

### Accessibility and Layout Improvements

I used font inheritance through the body element to keep the typography consistent across the website. I also added different link hover colors to make interactive elements easier to recognize.

These changes help make the website more readable, organized, and comfortable to use while keeping the same color palette and overall design across all three pages.

## Week 7: CSS Logic & User Experience

### Hero Section Background

I updated the Home page hero section by moving the musical instruments image from an inline HTML image to a CSS background. I used a linear gradient overlay to make the heading and tagline easier to read against the image.

The hero section uses `background-size: cover` so the image fills the available area without stretching. I used `background-position: center top` to keep the upper part of the image visible and maintain its focal point. The `min-height: 60vh` property allows the hero section to adjust to the viewport height instead of relying on a fixed pixel height.

### Component Background and Descendant Selectors

I added a subtle AI-generated geometric texture as the background of the Popular Instrument Families component. The image is stored in the `images` folder as `component-texture.png`.

I used the `.tip-card` class to style the component and the descendant selector `.tip-card h2` to style only the heading inside that component. This keeps the component heading separate from other headings on the website.

### Specificity Audit

The descendant selector `.tip-card h2` has a specificity score of **0,1,1**:

- ID selectors: 0
- Class selectors: 1 (`.tip-card`)
- Element selectors: 1 (`h2`)

The global `h2` selector has a specificity score of **0,0,1**. The `.tip-card h2` selector has higher specificity, so its heading color and text-shadow rules override the global `h2` styling inside the tip card. Other headings outside the component continue to use the global heading styles unless another more specific rule applies.

### Interactive Link States

I added link pseudo-classes to improve the website's interactive experience:

- `:link` styles links that have not been visited.
- `:visited` styles links that have already been visited.
- `:hover` changes the link appearance when the mouse moves over it.
- `:focus-visible` provides a visible outline when a user navigates with a keyboard.
- `:active` styles a link while it is being activated.

I kept the link spacing and border dimensions consistent between normal and hover states to prevent unwanted layout movement.

### Custom List Markers

I used the `li::marker` pseudo-element to replace the default list bullets with a musical note symbol. This gives the instrument list a visual detail that matches the website's musical theme while keeping the list content readable.

## Week 8: Responsive Layout & Flexbox/Grid Engineering

### Global Wrapper and Responsive Images

I added a reusable `.wrapper` with a maximum width of 1100px to keep content centered. I also used `max-inline-size: 100%` on images and figures to prevent overflow.

### Flexbox Navigation

I used Flexbox to arrange the header and navigation. Removing the default UL margin and padding fixed unwanted spacing and improved alignment. I used `gap` to maintain consistent spacing between links.

### Responsive Grid and Breakpoint

I used CSS Grid to display the introduction text and image in one column on smaller screens and two equal columns above 700px. This breakpoint provides enough room for both columns.

### Responsive Typography and Nested Media Queries

I used nested media queries inside heading and layout selectors to adjust styles for wider screens. Keeping responsive rules near their related selectors makes the CSS easier to read and maintain.

## Week 9: Final Deployment and Subpages

### Final Deployment

I created a `final` folder in my public GitHub repository and copied the complete website project into it, including the HTML files, CSS, and images. This folder contains the deployed version of my website.

### Week 9 Sub Pages

I added two new subpages to provide more detailed information about topics introduced on my existing website pages.

**1. Understanding Instrument Families**

This page explains different musical instrument families, including string, percussion, and keyboard instruments. I chose this topic because the Home page introduces popular instrument families but does not explain each group in detail.

The new page is linked from the Popular Instrument Families section on the Home page and from the Choosing Your First Instrument page. These links allow visitors to explore the different instrument groups before deciding which instrument they want to learn.

**2. Caring for Your Musical Instrument**

This page explains basic instrument cleaning, proper storage, and regular maintenance. I chose this topic because beginners need to understand how to protect their instruments while learning and practicing.

The new page is linked from the Instrument Tips page. This connection provides visitors with additional guidance about taking care of their instruments after learning basic practice habits.

### Grid Layout and Responsive Design

I created a unique three-column CSS Grid section on the Understanding Instrument Families page. Each column presents a different instrument family. On smaller screens, the grid changes to a single-column layout to make the content easier to read.

I also maintained the existing responsive feature grid and used media queries to adjust the layout for different screen sizes.

### Semantic Images and Captions

I used semantic `<figure>` and `<figcaption>` elements to provide descriptions for informative images. The captions use a smaller italic font and a subtle border to distinguish them from the main content.

### Second Hero Style

I introduced a compact hero style for the two new subpages. Unlike the taller Home page hero, the compact hero uses a shorter gradient background and less vertical space. This allows visitors to reach the main content more quickly.

### Navigation and Consistency

I kept the same primary navigation, wrapper system, and site footer across the pages. I also used the `active-page` class to identify the current page in the navigation where applicable.