
### **1. File Structure**

- **Organize by feature/module**:
  ```
  src/
  ├── components/
  ├── pages/
  ├── hooks/
  ├── utils/
  ├── styles/
  └── types/
  ```

- **Naming convention**:
  - **File names**: Use **PascalCase** for component and type files (e.g., `MyComponent.tsx`, `UserProfile.tsx`).
  - **Folders**: Use **kebab-case** for folders (e.g., `user-profile`).

### **2. TypeScript Best Practices**

- **Explicit types for function components**:
  - Use `React.FC` for functional components when explicitly typing.
  - For props, use interfaces or types.

  ```tsx
  // Preferred
  import React from 'react';

  interface MyComponentProps {
    title: string;
    isActive: boolean;
  }

  const MyComponent: React.FC<MyComponentProps> = ({ title, isActive }) => {
    return <div>{title}</div>;
  };

  export default MyComponent;
  ```

  Avoid:
  ```tsx
  const MyComponent = ({ title, isActive }) => {
    return <div>{title}</div>;
  };
  ```

- **Define types for state**:
  - Always define types for `useState` and `useReducer`.

  ```tsx
  const [count, setCount] = useState<number>(0);
  ```

### **3. JSX Best Practices**

- **Always use self-closing tags for void elements**:
  ```tsx
  <input />
  <img />
  ```

- **Consistent JSX spacing**:
  - Add spaces around curly braces when embedding expressions: `{"text"}` instead of `{"text"}`.
  - Align multi-line props for readability:
    ```tsx
    <Button
      onClick={handleClick}
      disabled={isDisabled}
      variant="primary"
    />
    ```

- **Avoid nesting unnecessary tags**:
  If a wrapper tag doesn't add value, don't use it:
  ```tsx
  // Avoid
  <div>
    <span>{title}</span>
  </div>

  // Preferred
  <span>{title}</span>
  ```

### **4. Hooks and Component Lifecycle**

- **Use hooks in function components** only.
- **Organize hooks**:
  - Custom hooks should be placed in the `hooks/` directory.
  - Name custom hooks with the prefix `use` (e.g., `useFetch`, `useAuth`).
  
  ```tsx
  const useFetch = (url: string) => {
    const [data, setData] = useState(null);
    const [error, setError] = useState<null | string>(null);

    useEffect(() => {
      fetch(url)
        .then(res => res.json())
        .then(setData)
        .catch(err => setError(err.message));
    }, [url]);

    return { data, error };
  };
  ```

- **Always handle errors in hooks**.

### **5. Props and State**

- **Prop Destructuring**:
  - Always destructure props in the function signature.
  
  ```tsx
  interface ButtonProps {
    label: string;
    onClick: () => void;
  }

  const Button: React.FC<ButtonProps> = ({ label, onClick }) => {
    return <button onClick={onClick}>{label}</button>;
  };
  ```

- **Use defaultProps**:
  - Provide default values for optional props.

  ```tsx
  Button.defaultProps = {
    label: 'Click me',
  };
  ```

### **6. Event Handlers**

- **Explicitly type event handlers** using `React.FormEvent`, `React.ChangeEvent`, or `React.MouseEvent` as needed.

  ```tsx
  const handleClick = (event: React.MouseEvent<HTMLButtonElement>) => {
    console.log('Button clicked');
  };
  ```

- **Avoid inline arrow functions** in JSX for better performance.
  ```tsx
  // Avoid
  <button onClick={() => setCount(count + 1)}>Increment</button>
  
  // Preferred
  const handleIncrement = () => setCount(count + 1);
  <button onClick={handleIncrement}>Increment</button>
  ```

### **8. Component Naming**

- **Use PascalCase for component names**:
  ```tsx
  // Preferred
  const Header: React.FC = () => {
    return <h1>Header</h1>;
  };
  ```

- **Use camelCase for functions and variables**:
  ```tsx
  const fetchData = async () => { ... };
  ```

### **9. Error Boundaries**

- Always implement an **ErrorBoundary** for catching rendering errors.

  ```tsx
  class ErrorBoundary extends React.Component {
    state = { hasError: false };

    static getDerivedStateFromError() {
      return { hasError: true };
    }

    componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
      console.log(error, errorInfo);
    }

    render() {
      if (this.state.hasError) {
        return <h1>Something went wrong!</h1>;
      }
      return this.props.children;
    }
  }
  ```

### **10. Testing**

- **Write tests** for your components using **React Testing Library** and **Jest**.
  - Always test the component's output based on the given props.
  - Prefer shallow renders to avoid unnecessary complexity.
  
  ```tsx
  import { render, screen } from '@testing-library/react';
  import MyComponent from './MyComponent';

  test('renders title', () => {
    render(<MyComponent title="Hello" isActive={true} />);
    const titleElement = screen.getByText(/hello/i);
    expect(titleElement).toBeInTheDocument();
  });
  ```

---

### **11. General Guidelines**

- **No console logs** in production code. Use a logging utility if needed.
- **Linting**: Set up **ESLint** with the **TypeScript plugin** for consistent code formatting.
- **Prettier**: Set up **Prettier** for automatic formatting on save.
- **Avoid complex logic in TSX**: Keep TSX simple. Move logic to functions outside JSX for readability.
