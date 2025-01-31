# JavaScript Style Guide

## 1. Naming Conventions

### 1.1 Variable Names
- Use `camelCase` for variable and function names.
  ```javascript
  let firstName = 'John';
  let calculateTotalPrice = (price, tax) => price + tax;
  ```

### 1.2 Constants
- Use `UPPER_CASE` for constants.
  ```javascript
  const MAX_SIZE = 100;
  ```

### 1.3 Classes
- Use `PascalCase` for class names.
  ```javascript
  class Employee {
    constructor(name) {
      this.name = name;
    }
  }
  ```

### 1.4 Methods
- Use `camelCase` for method names.
  ```javascript
  class Person {
    setName(name) {
      this.name = name;
    }
  }
  ```

## 2. Formatting

### 2.1 Indentation
- Use **4 spaces** for indentation (no tabs).
  ```javascript
  function greet() {
      console.log('Hello, world!');
  }
  ```

### 2.2 Line Length
- Try to limit each line to **80 characters** (maximum 100 characters).
- Use best judgement for long lines, maximizing code readability.
  
### 2.3 Semicolons
- Always use semicolons to terminate statements.
  ```javascript
  let x = 10;
  ```

### 2.4 Whitespace
- Place a space after `if`, `for`, `while`, and `catch` keywords.
  ```javascript
  if (x > 0) {
    console.log('Positive');
  }
  ```

- No space before the parentheses in control structures.
  ```javascript
  for (let i = 0; i < 10; i++) {
    console.log(i);
  }
  ```

### 2.5 Curly Braces
- Always use curly braces for control structures, even if the body has one statement.
  ```javascript
  if (x > 0) {
    console.log('Positive');
  }
  ```

- Place the opening curly brace on the same line.
  ```javascript
  function myFunction() {
    console.log('Hello');
  }
  ```

### 2.6 Blank Lines
- Use blank lines to separate functions, methods, and blocks of code inside functions.

## 3. Comments

### 3.1 Block Comments
- Use block comments for describing larger code sections.
  ```javascript
  /*
   * This function calculates the total price of an item including tax.
   * It accepts two arguments: price and tax.
   */
  function calculateTotalPrice(price, tax) {
    return price + tax;
  }
  ```

### 3.2 Inline Comments
- Use inline comments sparingly and only when necessary.
  ```javascript
  let price = 100; // Base price of the item
  ```

### 3.3 Documentation Comments
- Use JSDoc style for function documentation.
  ```javascript
  /**
   * Adds two numbers together.
   * @param {number} a - The first number.
   * @param {number} b - The second number.
   * @return {number} The sum of a and b.
   */
  function add(a, b) {
    return a + b;
  }
  ```

## 4. Code Structure

### 4.1 Functions
- Functions should be declared using `function` keyword, not as expressions.
  ```javascript
  function sum(a, b) {
    return a + b;
  }
  ```

- If the function does not need to return a value, use `void`.
  ```javascript
  function logMessage(message) {
    console.log(message);
  }
  ```

### 4.2 Avoid Global Variables
- Avoid polluting the global namespace by wrapping your code in a function or module.
  ```javascript
  (function() {
    let privateVariable = 'I am private';
  })();
  ```

## 5. Language Features

### 5.1 ES6 Features
- Prefer `let` and `const` over `var`.
  ```javascript
  const name = 'John';
  let age = 25;
  ```

### 5.2 Arrow Functions
- Use arrow functions for anonymous functions when possible.
  ```javascript
  const add = (a, b) => a + b;
  ```

### 5.3 Template Literals
- Use template literals for string concatenation.
  ```javascript
  let name = 'John';
  let greeting = `Hello, ${name}!`;
  ```

### 5.4 Destructuring
- Use destructuring for object and array assignments when possible.
  ```javascript
  const person = { name: 'John', age: 30 };
  const { name, age } = person;
  ```

### 5.5 Default Parameters
- Use default parameters for function arguments when possible.
  ```javascript
  function greet(name = 'Guest') {
    console.log(`Hello, ${name}!`);
  }
  ```

## 6. Error Handling

### 6.1 Try/Catch
- Use try/catch blocks for exception handling. Always catch specific exceptions.
  ```javascript
  try {
    throw new Error('Something went wrong');
  } catch (error) {
    console.error(error.message);
  }
  ```

## 7. Miscellaneous

### 7.1 Avoid Using `eval()`
- Do not use `eval()` as it can lead to security risks and performance issues.

### 7.2 Avoid `with` Statements
- Do not use `with` statements, as they make code harder to understand and can create unexpected behaviors.

## 8. Testing

### 8.1 Unit Testing
- Write unit tests for all critical functionality.
- Use a consistent testing framework (e.g., Mocha, Jasmine, Jest).

### 8.2 Test Naming
- Name tests clearly to describe the behavior they are testing.
  ```javascript
  describe('sum function', () => {
    it('should return the correct sum of two numbers', () => {
      assert.equal(sum(1, 2), 3);
    });
  });
  ```

## 9. Version Control

### 9.1 Commit Messages
- Use clear, concise commit messages.
- Follow the format: `type: description`.
  - Types can include `feat`, `fix`, `docs`, `chore`, etc.
  ```bash
  feat: add new feature for user authentication
  fix: resolve issue with null pointer exception
  ```

### 9.2 Branch Naming
- Use consistent and descriptive branch names.
  ```bash
  feature/user-authentication
  bugfix/fix-null-pointer
  ```

## 10. Conclusion
Follow these guidelines to ensure your JavaScript code is consistent, readable, and maintainable. Proper coding conventions help developers collaborate more effectively and make code easier to manage in the long term.


Based on [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html)