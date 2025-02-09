# React TypeScript Style Guide

## Component Structure

### File Organization

```typescript
// 1. Imports
import { type ReactElement, type PropsWithChildren } from 'react';
import { useCallback, useState } from 'react';

// 2. Types and Interfaces
interface ComponentProps {
  /** Document your props */
  title: string;
}

// 3. Constants/Utils (component-specific)
const ANIMATION_DURATION = 200;
const formatTitle = (title: string): string => title.toUpperCase();

// 4. Component Definition
export const Component = ({ title }: PropsWithChildren<ComponentProps>): ReactElement => {
  // 5. Hooks
  const [isOpen, setIsOpen] = useState<boolean>(false);

  // 6. Derived State
  const displayTitle = formatTitle(title);

  // 7. Event Handlers
  const handleClick = useCallback(() => {
    setIsOpen(prev => !prev);
  }, []);

  // 8. Main Render
  return (
    <div>
      <header className="flex items-center justify-between">
        <h2>{displayTitle}</h2>
      </header>
      <main>{children}</main>
    </div>
  );
};
```

## Best Practices

### Type Safety

1. **Prop Types**

   ```typescript
   // ✅ Good
   import { MouseEvent, ReactNode, HTMLButtonElement } from 'react';

   interface ButtonProps {
     variant: 'primary' | 'secondary';
     size?: 'sm' | 'md' | 'lg';
     onClick: (event: MouseEvent<HTMLButtonElement>) => void;
     children: ReactNode;
   }

   // ❌ Bad
   interface ButtonProps {
     variant: string; // Too loose
     size: string; // Too loose
     onClick: any; // Avoid 'any'
     children: any; // Avoid 'any'
   }
   ```

2. **Event Handlers**

   ```typescript
   // ✅ Good
   const handleChange = (event: ChangeEvent<HTMLInputElement>): void => {
     setValue(event.target.value);
   };

   // ❌ Bad
   const handleChange = (e) => {
     // Missing type annotation
     setValue(e.target.value);
   };
   ```

### Hooks Usage

1. **Dependencies**

   ```typescript
   // ✅ Good
   const memoizedValue = useMemo(
     () => expensiveCalculation(prop1, prop2),
     [prop1, prop2]
   );

   // ❌ Bad
   const memoizedValue = useMemo(
     () => expensiveCalculation(prop1, prop2),
     [] // Missing dependencies
   );
   ```

2. **Custom Hooks**

   ```typescript
   // ✅ Good
   export const useWindowSize = () => {
     const [size, setSize] = useState<{ width: number; height: number }>({
       width: window.innerWidth,
       height: window.innerHeight,
     });

     useEffect(() => {
       const handleResize = () => {
         setSize({ width: window.innerWidth, height: window.innerHeight });
       };

       window.addEventListener('resize', handleResize);
       return () => window.removeEventListener('resize', handleResize);
     }, []);

     return size;
   };
   ```

### TailwindCSS Patterns

1. **Class Organization**

   ```tsx
   // ✅ Good
   <div className="hover:shadow-md text-sm bg-white flex w-full p-4 relative border">

   // ❌ Bad
   <div
     className={`
       relative flex items-center   /* Layout */
       w-full max-w-md p-4         /* Sizing/Spacing */
       text-sm font-medium         /* Typography */
       bg-white                    /* Background */
       border border-gray-200      /* Border */
       rounded-lg shadow-sm        /* Effects */
       transition-all duration-200 /* Animation */
       hover:shadow-md             /* Interactions */
     `}
   >
   ```

2. **Responsive Design**

```tsx
// ✅ Good
<div className="sm:space-x-4 flex-col space-y-4 sm:flex-row">

// ❌ Bad
<div className="
  flex-col sm:flex-row    /* Stack on mobile, row on desktop */
  space-y-4 sm:space-y-0  /* Vertical spacing on mobile only */
  sm:space-x-4           /* Horizontal spacing on desktop */
">
```

### State Management

1. **Local State**

   ```typescript
   // ✅ Good
   interface FormState {
     username: string;
     password: string;
     errors: Record<string, string>;
   }

   const defaultFormState: FormState = {
     username: '',
     password: '',
     errors: {},
   };

   const [formState, setFormState] = useState<FormState>(defaultFormState);

   // ❌ Bad
   const [username, setUsername] = useState('');
   const [password, setPassword] = useState('');
   const [errors, setErrors] = useState({});
   ```

2. **Complex State Updates**

```typescript
// ✅ Good
const updateField = useCallback((field: keyof FormState, value: string) => {
  setFormState((prev) => ({
    ...prev,
    [field]: value,
    errors: { ...prev.errors, [field]: validateField(field, value) },
  }));
}, []);

// ❌ Bad
const updateField = (field, value) => {
  const newState = formState; // Mutating reference
  newState[field] = value;
  setFormState(newState);
};
```

## Performance Optimization

### Memoization

```typescript
// ✅ Good
export const ExpensiveComponent = memo(({ data, onAction }: Props) => {
  return (
    // Component content
  );
}, (prevProps, nextProps) => {
  return isEqual(prevProps.data, nextProps.data);
});

// ❌ Bad - Memoizing without proper comparison
export const ExpensiveComponent = memo(({ data, onAction }: Props) => {
  return (
    // Component content
  );
});
```

### Render Optimization

```typescript
// ✅ Good
const MyComponent = ({ items }: Props): ReactElement => {
  // Memoize expensive transformations
  const processedItems = useMemo(() => items.map(processItem), [items]);

  // Memoize callback handlers
  const handleClick = useCallback((id: string) => {
    // Handle click
  }, []);

  return (
    <ul>
      {processedItems.map((item) => (
        <ListItem
          key={item.id}
          data={item}
          onClick={handleClick}
        />
      ))}
    </ul>
  );
};
```

## Testing Patterns

```typescript
// ✅ Good
describe('Component', () => {
  it('renders with required props', () => {
    const { getByText } = render(
      <Component title="Test Title">
        Content
      </Component>
    );

    expect(getByText('Test Title')).toBeInTheDocument();
    expect(getByText('Content')).toBeInTheDocument();
  });

  it('handles user interactions', () => {
    const handleClick = jest.fn();
    const { getByRole } = render(
      <Component onClick={handleClick}>
        Click Me
      </Component>
    );

    fireEvent.click(getByRole('button'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```
