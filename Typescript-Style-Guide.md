# TypeScript Style Guide 

---

## 1. File Structure

- **Use one file per class**: Each TypeScript file should ideally contain one class or module.
- **Naming conventions**:
    - Use `PascalCase` for class, interface, and type names.
    - Use `camelCase` for variable and function names.

---

## 2. Naming Conventions

### File and Folder Names
- Use **kebab-case** for filenames.
- Use **camelCase** for folder names.
- Use **PascalCase** for TypeScript type and interface names.

### Variables and Functions
- **Variables**: Use `camelCase`.
- **Constants**: Use `UPPER_SNAKE_CASE` for constants.
- **Function names**: Use `camelCase` for functions.
- **Class names**: Use `PascalCase` for classes.
  
### Interface and Type Aliases
- Prefix interfaces with `I` (optional but encouraged).
- Use `PascalCase` for interface and type names.

---

## 3. Type Annotations

- **Explicit Types**: Always prefer explicit type annotations, especially for function parameters and return types. This ensures clarity for developers who use your code.
    ```ts
    // Good
    function add(a: number, b: number): number {
      return a + b;
    }
    
    // Avoid
    const add = (a, b) => a + b;
    ```

- **Use `any` sparingly**: Avoid using `any` unless it's absolutely necessary. If a type can be inferred, allow TypeScript to do so.

    ```ts
    // Avoid
    let value: any = 'Hello';

    // Better
    let value = 'Hello';  // Type inferred as string
    ```

---

## 4. Code Formatting

### Indentation
- Use **4 spaces** for indentation (not tabs).

### Line Length
- Limit lines to around **80 characters**. If necessary, you may extend to **120 characters** but try to avoid.

### Semicolons
- Always use semicolons at the end of statements.

### Spacing
- **Function parentheses**: No spaces inside function parentheses.
    ```ts
    // Good
    function foo(bar: number): void {}

    // Avoid
    function foo (bar: number): void {}
    ```
  
- **Spaces in expressions**: Add a space before and after operators, except for type annotations.

    ```ts
    // Good
    let x = 10 + 5;

    // Avoid
    let x=10+5;
    ```

---

## 5. Variables and Constants

- **Use `const` by default**: Always use `const` unless a variable's value is reassigned (use `let` if the variable is mutable).
  
- **Prefer `const` over `let`** for variables that are not reassigned.

---

## 6. Functions

- **Arrow Functions**: Prefer arrow functions for anonymous functions and callbacks.
  
    ```ts
    // Good
    const sum = (a: number, b: number): number => a + b;

    // Avoid
    function sum(a: number, b: number): number { return a + b; }
    ```

- **Function Expressions**: Avoid using function expressions unless necessary for closures or callbacks.

---

## 7. Classes

- **Public/Private modifiers**: Use access modifiers for class properties and methods.
  
    ```ts
    class Person {
      public name: string;
      private age: number;

      constructor(name: string, age: number) {
        this.name = name;
        this.age = age;
      }
    }
    ```

- **Methods**: Use methods instead of creating functions outside the class to define functionality related to the class.

---

## 8. Interfaces

- **Use interfaces for object shapes**: If you're defining the shape of an object, use an interface instead of a type alias.
  
    ```ts
    // Good
    interface Person {
      name: string;
      age: number;
    }

    // Avoid
    type Person = {
      name: string;
      age: number;
    };
    ```

- **Function Types**: If you need to define a function type, use `Function` as a fallback.
  
    ```ts
    // Good
    interface Greet {
      (name: string): string;
    }
    ```

---

## 9. Error Handling

- Use `try-catch` blocks when handling errors.
- Always log or throw specific error messages to ensure debugging is easier.

    ```ts
    try {
      // code that might fail
    } catch (error) {
      console.error('An error occurred:', error);
      throw error;
    }
    ```

---

## 10. Imports and Exports

### Default Exports
- Prefer **named exports** over default exports to avoid conflicts and make refactoring easier.

    ```ts
    // Good
    export function add(a: number, b: number): number {
      return a + b;
    }

    // Avoid
    export default function add(a: number, b: number): number {
      return a + b;
    }
    ```

### Import Style
- Group imports logically (e.g., third-party, internal).
- Always use absolute imports, if your project supports it.

    ```ts
    import { foo } from 'module';
    import { Bar } from './bar';
    ```

---

This style guide is based on [Google's TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html).