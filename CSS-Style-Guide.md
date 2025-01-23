# CSS Style Guide

## 1. General Guidelines

### 1.1 Use Standard CSS Syntax
- Stick to standard CSS syntax with properties, values, and semicolons.
  ```css
  /* Correct */
  .container {
    width: 100%;
    padding: 20px;
  }
  ```

### 1.2 Use External Stylesheets
- Always use external stylesheets for CSS, avoiding inline styles and `<style>` tags in HTML files.
  ```html
  <link rel="stylesheet" href="styles.css">
  ```

### 1.3 CSS Reset
- Consider using a CSS reset or normalize approach to ensure consistent styling across browsers.
  ```css
  /* Example of a simple reset */
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }
  ```

### 1.4 Use Valid CSS Properties and Values
- Always use valid CSS properties and values according to the W3C specifications.

## 2. Formatting

### 2.1 Indentation
- Use **2 spaces** for indentation (do not use tabs).
  ```css
  .container {
    width: 100%;
    padding: 20px;
  }
  ```

### 2.2 Selector and Property Spacing
- Use a single space after each property name and value.
  ```css
  .header {
    font-size: 16px;
    color: #333;
  }
  ```

### 2.3 Use Empty Lines Between Rules
- Add a blank line between rules to improve readability.
  ```css
  .header {
    font-size: 16px;
  }

  .footer {
    font-size: 12px;
  }
  ```

### 2.4 Order of Properties
- Properties should be grouped logically, following a consistent order. A common order is:
  1. Positioning (e.g., `position`, `top`, `right`, `bottom`, `left`)
  2. Box model (e.g., `width`, `height`, `margin`, `padding`)
  3. Typography (e.g., `font`, `text-align`, `line-height`)
  4. Visuals (e.g., `background`, `color`, `border`)
  5. Miscellaneous (e.g., `transition`, `box-shadow`)
  
  ```css
  .box {
    position: relative;
    width: 100%;
    height: 100px;
    margin: 10px;
    padding: 20px;
    font-size: 14px;
    background-color: #f5f5f5;
    border: 1px solid #ccc;
  }
  ```

### 2.5 Use Consistent Units
- Use consistent units for similar properties. For example, use `px` or `em` for most properties, but be consistent in your usage.

## 3. CSS Selectors

### 3.1 Use Class and ID Selectors
- Prefer class selectors (`.class-name`) for styling over ID selectors (`#id-name`), except when necessary for unique elements.
  ```css
  /* Correct */
  .button {
    background-color: blue;
  }

  /* Avoid */
  #button {
    background-color: blue;
  }
  ```

### 3.2 Use Specific Selectors
- Avoid overly generic selectors to prevent unintended styles. For example, avoid using `div` selectors unless absolutely necessary.
  ```css
  /* Correct */
  .header {
    background-color: #333;
  }

  /* Avoid */
  div {
    background-color: #333;
  }
  ```

### 3.3 Use BEM Naming Convention for Classes
- Use **BEM (Block Element Modifier)** naming conventions for class names to make them more readable and maintainable.
  ```css
  .block__element--modifier {
    color: blue;
  }
  ```

### 3.4 Attribute Selectors
- Use attribute selectors sparingly, only when necessary.
  ```css
  input[type="text"] {
    border: 1px solid #ccc;
  }
  ```

## 4. Writing CSS Rules

### 4.1 Avoid Over-Specific Selectors
- Avoid making selectors overly specific or complicated. If possible, limit selectors to two or three class names.
  ```css
  /* Avoid overly specific selectors */
  html body div.container .content .item {
    font-size: 14px;
  }

  /* Use simple, clean selectors */
  .container .content .item {
    font-size: 14px;
  }
  ```

### 4.2 Use Shorthand Properties
- Use shorthand properties where possible to make the code more concise.
  ```css
  /* Correct */
  .box {
    margin: 10px 20px;
    padding: 5px 10px;
  }

  /* Avoid */
  .box {
    margin-top: 10px;
    margin-right: 20px;
    margin-bottom: 10px;
    margin-left: 20px;
  }
  ```

### 4.3 Avoid Using `!important`
- Avoid using `!important` unless absolutely necessary. It makes your CSS harder to override and debug.
  ```css
  /* Avoid this */
  .header {
    color: red !important;
  }
  ```

## 5. Typography

### 5.1 Use `rem` and `em` for Font Sizes
- Use `rem` or `em` units for font sizes, instead of pixels (`px`), for better scalability and responsiveness.
  ```css
  .header {
    font-size: 2rem;
  }
  ```

### 5.2 Line Height
- Set `line-height` to improve text readability. This value should be greater than 1, typically between 1.2 and 1.6.
  ```css
  .text {
    line-height: 1.5;
  }
  ```

### 5.3 Avoid Fixed Font Sizes
- Avoid using fixed font sizes (`px`) for body text. Use relative units like `rem` or `em` instead.
  ```css
  /* Correct */
  body {
    font-size: 1rem;
  }
  ```

## 6. Layout

### 6.1 Flexbox and Grid for Layouts
- Use **Flexbox** or **CSS Grid** for layouts, as they are more flexible and modern compared to older layout methods like floats.
  ```css
  /* Flexbox example */
  .container {
    display: flex;
    justify-content: space-between;
  }

  /* Grid example */
  .container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
  }
  ```

### 6.2 Avoid Using `float`
- Avoid using `float` for layout purposes. Use Flexbox or Grid instead.
  ```css
  /* Avoid using float for layout */
  .sidebar {
    float: left;
  }
  ```

### 6.3 Use `max-width` for Responsiveness
- Use `max-width` for responsive designs instead of fixed widths.
  ```css
  .container {
    max-width: 1200px;
    margin: 0 auto;
  }
  ```

## 7. Responsiveness

### 7.1 Use Media Queries for Responsiveness
- Use **media queries** to make your design responsive. Test across different screen sizes to ensure compatibility.
  ```css
  @media screen and (max-width: 768px) {
    .container {
      flex-direction: column;
    }
  }
  ```

### 7.2 Mobile-First Approach
- Use a mobile-first approach by designing for smaller screens first and adding larger styles as the viewport expands.
  ```css
  /* Mobile styles */
  .container {
    padding: 20px;
  }

  /* Larger screen styles */
  @media screen and (min-width: 768px) {
    .container {
      padding: 40px;
    }
  }
  ```

## 8. Performance

### 8.1 Minimize CSS File Size
- Minimize the size of your CSS files by removing unused rules, using shorthand properties, and utilizing CSS minifiers for production.

### 8.2 Avoid Overuse of `@import`
- Avoid excessive use of `@import` in CSS. Prefer `<link>` tags in the HTML `<head>` section to import stylesheets.
  ```html
  <!-- Correct -->
  <link rel="stylesheet" href="styles.css">

  <!-- Avoid using @import in CSS -->
  /* @import url('styles.css'); */
  ```

## 9. Comments

### 9.1 Use Comments for Section Labels
- Use comments to divide your stylesheet into logical sections. This helps maintain clarity and organization.
  ```css
  /* =Reset styles */
  * {
    margin: 0;
    padding: 0;
  }

  /* =Layout */
  .container {
    max-width: 1200px;
  }
  ```

### 9.2 Avoid Redundant Comments
- Avoid commenting on every single rule. Only use comments for important sections or complex code.

## 10. Conclusion

Following these guidelines ensures that your CSS code is clean, maintainable, and scalable. Consistency and readability are key to building a reliable and high-quality web project.

Based on [Google's CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html)