# HTML Style Guide

## 1. General Guidelines

### 1.1 Use HTML5 Doctype
- Always use the HTML5 doctype.
  ```html
  <!DOCTYPE html>
  ```

### 1.2 Use Lowercase for All HTML Tags and Attributes
- HTML tags and attributes should always be written in lowercase snake case.
  ```html
  <div id="header">Welcome</div>
  ```

### 1.3 Quotes Around Attributes
- Always use double quotes for attributes.
  ```html
  <input type="text" value="Enter your name">
  ```

### 1.4 Don't Use Inline Styles
- Avoid inline styles. Use CSS files or `<style>` tags for styling.
  ```html
  <!-- Avoid this: -->
  <div style="color: red; font-size: 16px;">Hello World</div>

  <!-- Instead, use an external stylesheet or <style> tag: -->
  <div class="greeting">Hello World</div>
  ```

## 2. Structure and Formatting

### 2.1 Indentation
- Use **4 spaces** for indentation (no tabs).
  ```html
  <div>
    <p>Paragraph content here.</p>
  </div>
  ```

### 2.2 Closing Tags
- Always close your HTML tags, even for self-closing tags like `<img>`.
  ```html
  <img src="image.jpg" alt="Description">
  ```

### 2.3 Use `<!DOCTYPE html>`
- Ensure the document type is specified at the top of the HTML document.
  ```html
  <!DOCTYPE html>
  ```

### 2.4 Nesting Elements
- Use proper nesting for elements, ensuring that elements are closed in the correct order.
  ```html
  <ul>
    <li>Item 1</li>
    <li>Item 2</li>
  </ul>
  ```

## 3. Tag Usage

### 3.1 Use Semantic Elements
- Use semantic HTML elements to improve accessibility and SEO.
  ```html
  <header>Header Content</header>
  <nav>Navigation Links</nav>
  <article>Article Content</article>
  <footer>Footer Content</footer>
  ```

### 3.2 `alt` Attribute for Images
- Always use the `alt` attribute for `<img>` elements, even if it's empty.
  ```html
  <img src="logo.png" alt="Company Logo">
  ```

### 3.3 Use `<button>` for Actions
- Use `<button>` for interactive actions, not `<a>` or other elements.
  ```html
  <button onclick="submitForm()">Submit</button>
  ```

### 3.4 Avoid `<b>` and `<i>`
- Avoid using `<b>` and `<i>` for styling. Use CSS for styling.
  ```html
  <strong>This is important text</strong> instead of <b>bold</b>
  <em>This is emphasized text</em> instead of <i>italic</i>
  ```

### 3.5 Avoid `<font>` Tag
- Do not use the `<font>` tag for styling text. Use CSS instead.
  ```html
  <span style="font-family: Arial;">Text</span> instead of <font face="Arial">Text</font>
  ```

## 4. Attributes

### 4.1 Attribute Order
- Always use a consistent order for attributes: `id`, `class`, `type`, `name`, `value`, etc.
  ```html
  <input id="username" class="form-control" type="text" name="username" value="">
  ```

### 4.2 Avoid Redundant Attributes
- Do not use redundant or unnecessary attributes like `type="text"` on `<input>` elements where `text` is the default.
  ```html
  <input type="text" id="username"> <!-- Avoid using type="text" -->
  ```

### 4.3 Use `for` Attribute with `<label>`
- Always use the `for` attribute with `<label>` elements to improve accessibility.
  ```html
  <label for="username">Username</label>
  <input id="username" type="text">
  ```

## 5. Comments

### 5.1 Use Comments to Explain Complex Code
- Use comments to explain complex or non-obvious parts of your HTML code.
  ```html
  <!-- This section contains the main navigation links -->
  <nav>
    <a href="/home">Home</a>
    <a href="/about">About</a>
  </nav>
  ```

### 5.2 Avoid Excessive Comments
- Avoid excessive or unnecessary comments. Comments should be used only when the purpose of the code isn't obvious.

### 5.3 Comment Format
- Use the proper format for HTML comments:
  ```html
  <!-- Comment text here -->
  ```

## 6. Accessibility

### 6.1 Use ARIA Attributes for Enhanced Accessibility
- Use ARIA (Accessible Rich Internet Applications) attributes to enhance accessibility where necessary.
  ```html
  <button aria-label="Close" onclick="closeWindow()">X</button>
  ```

### 6.2 Form Accessibility
- Use `<label>` elements and `aria-*` attributes to ensure forms are accessible.
  ```html
  <label for="email">Email:</label>
  <input id="email" type="email">
  ```

### 6.3 Ensure Proper Headings Hierarchy
- Maintain a logical heading structure using `<h1>`, `<h2>`, `<h3>`, etc.
  ```html
  <h1>Main Title</h1>
  <h2>Subheading</h2>
  <h3>Sub-subheading</h3>
  ```

## 7. Best Practices

### 7.1 Avoid Inline JavaScript
- Avoid using inline JavaScript in HTML tags. Always link to external `.js` files.
  ```html
  <!-- Avoid inline JavaScript: -->
  <button onclick="alert('Hello')">Click Me</button>

  <!-- Use external JavaScript files: -->
  <script src="script.js"></script>
  ```

### 7.2 External CSS and JavaScript
- Link external CSS and JavaScript files in the `<head>` section.
  ```html
  <link rel="stylesheet" href="styles.css">
  <script src="script.js"></script>
  ```

### 7.3 Use `<meta>` Tags for Character Encoding
- Always define the character encoding in the `<head>` section.
  ```html
  <meta charset="UTF-8">
  ```

### 7.4 Avoid Deprecated Elements
- Avoid using deprecated elements and attributes like `<center>`, `<font>`, `<b>`, etc.

## 8. Scripts and Styles

### 8.1 External Stylesheets
- Always use external stylesheets for CSS to keep HTML clean and maintainable.
  ```html
  <link rel="stylesheet" href="styles.css">
  ```

### 8.2 External JavaScript Files
- Link external JavaScript files just before the closing `</body>` tag.
  ```html
  <script src="script.js"></script>
  ```

## 9. Validation and Testing

### 9.1 Validate HTML
- Always validate your HTML using the W3C validator to ensure it's well-formed and standards-compliant.

### 9.2 Cross-browser Testing
- Test your HTML across multiple browsers and devices to ensure compatibility.

## 10. Conclusion

Follow these guidelines to maintain clean, consistent, and accessible HTML code. Well-written HTML enhances readability, improves maintainability, and ensures a better user experience across devices and browsers.

Based on [Googles HTML Style Guide](https://google.github.io/styleguide/htmlcssguide.html)