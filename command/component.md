---
description: Create a new React component following the Container / Presentation pattern
model: opencode/grok-code
---

Create a new React component following the **Container / Presentation pattern**, fully compatible with **TypeScript**.

## Usage

```
/component <ComponentName> [--container] [--test] [--path=<relativePath>] [--test-path=<relativePath>] [--force]
```

## Arguments

### Required
- **ComponentName**: The name of the component in PascalCase (e.g., `UserProfile`, `ProductCard`)

### Optional Flags
- `--container`: Create a Container component alongside the Presentation component
- `--test`: Generate test files for the component(s)
- `--path=<relativePath>`: Override the default component path (default: `./src/components/`)
- `--test-path=<relativePath>`: Override the default test path (default: same folder as component)
- `--force`: Create missing folders without prompting

---

## Examples

```bash
# Create only a Presentation component
/component Button

# Create both Presentation and Container components
/component UserProfile --container

# Create component with tests in the same folder
/component Button --test

# Create component with tests in a custom location
/component UserProfile --container --test --test-path=./src/__tests__/components/

# Create component in a custom path with tests
/component Modal --path=./src/ui/components/ --test

# Create with everything, forcing folder creation
/component Dashboard --container --test --test-path=./tests/unit/ --force
```

---

## Argument Parsing

**Input**: `$ARGUMENTS` contains the full argument string.

**Parsing logic**:
1. Split `$ARGUMENTS` by spaces
2. First non-flag argument = `ComponentName` (required, must be PascalCase)
3. Parse flags:
   - If `--container` is present → create Container component
   - If `--test` is present → create test files
   - If `--path=<value>` is present → use custom component path
   - If `--test-path=<value>` is present → use custom test path
   - If `--force` is present → skip confirmation prompts

**Validation**:
- ComponentName must be in PascalCase (starts with uppercase, no spaces, alphanumeric)
- If ComponentName is missing or invalid, show error and usage example
- `--test-path` requires `--test` to be present

**Example parsing**:
```
Input: "UserProfile --container --test --test-path=./src/__tests__/"
→ ComponentName: "UserProfile"
→ createContainer: true
→ createTests: true
→ componentPath: "./src/components/"
→ testPath: "./src/__tests__/"
→ force: false
```

---

## Target Path Rules

### Component Path
1. **Default behavior**: Components are created inside the current execution path
2. **Default structure**: `{currentPath}/src/components/{ComponentName}/`
3. **Custom path**: If `--path` is provided, use it instead of default
4. **Missing folders**:
   - If `src/` or `src/components/` **do not exist** in the target path:
     - **With `--force` flag**: Create folders automatically
     - **Without `--force` flag**: Prompt the user:
       ```
       ⚠️  The folder structure does not exist.
       
       Options:
       1. Create missing folders: {targetPath}
       2. Cancel and run the command from a different path
       
       Choose an option (1/2):
       ```
5. **Never** create files outside the current execution path unless explicitly confirmed

### Test Path
1. **Default behavior**: Tests are created in the **same folder** as the component
2. **Custom path**: If `--test-path` is provided, tests are created there
3. **Common patterns**:
   - Same folder: `./src/components/{ComponentName}/{ComponentName}.test.tsx`
   - Separate __tests__ folder: `./src/components/{ComponentName}/__tests__/{ComponentName}.test.tsx`
   - Global tests folder: `./src/__tests__/components/{ComponentName}.test.tsx`
   - Tests root: `./tests/unit/components/{ComponentName}.test.tsx`

---

## Folder Structure

### Without `--container` and without `--test`:
```
src/
├── components/
│   └── {ComponentName}/
│       ├── {ComponentName}.tsx
│       └── index.ts
```

### With `--container`, without `--test`:
```
src/
├── components/
│   └── {ComponentName}/
│       ├── {ComponentName}.tsx
│       ├── {ComponentName}Container.tsx
│       └── index.ts
```

### With `--test` (default: same folder):
```
src/
├── components/
│   └── {ComponentName}/
│       ├── {ComponentName}.tsx
│       ├── {ComponentName}.test.tsx
│       └── index.ts
```

### With `--container` and `--test` (default: same folder):
```
src/
├── components/
│   └── {ComponentName}/
│       ├── {ComponentName}.tsx
│       ├── {ComponentName}.test.tsx
│       ├── {ComponentName}Container.tsx
│       ├── {ComponentName}Container.test.tsx
│       └── index.ts
```

### With `--test --test-path=./src/__tests__/`:
```
src/
├── components/
│   └── {ComponentName}/
│       ├── {ComponentName}.tsx
│       └── index.ts
└── __tests__/
    ├── {ComponentName}.test.tsx
    └── {ComponentName}Container.test.tsx  (if --container)
```

---

## File Templates

### Presentation Component (`{ComponentName}.tsx`)

```tsx
export type {ComponentName}Props = {
  // Add your props here
};

const {ComponentName} = (props: {ComponentName}Props) => {
  return (
    <div>
      {/* Your component UI here */}
      <h1>{ComponentName}</h1>
    </div>
  );
};

export default {ComponentName};
```

### Container Component (`{ComponentName}Container.tsx`) – Only with `--container`

```tsx
import {ComponentName} from "./{ComponentName}";
import type { {ComponentName}Props } from "./{ComponentName}";

const {ComponentName}Container = () => {
  // ✅ Business logic, hooks, data fetching, state management, etc.
  
  const componentProps: {ComponentName}Props = {
    // Map your logic to props
  };

  return <{ComponentName} {...componentProps} />;
};

export default {ComponentName}Container;
```

### Barrel Export (`index.ts`)

**With `--container` flag:**
```ts
export { default } from "./{ComponentName}Container";
export { default as {ComponentName} } from "./{ComponentName}";
export * from "./{ComponentName}";
```

**Without `--container` flag:**
```ts
export { default } from "./{ComponentName}";
export * from "./{ComponentName}";
```

---

## Test File Templates

### Presentation Component Test (`{ComponentName}.test.tsx`)

**Note**: Import path depends on `--test-path`:
- If tests are in the same folder: `import {ComponentName} from "./{ComponentName}";`
- If tests are in a different folder: calculate relative path or use absolute imports

```tsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import {ComponentName} from "./{ComponentName}";
import type { {ComponentName}Props } from "./{ComponentName}";

describe("{ComponentName}", () => {
  const defaultProps: {ComponentName}Props = {
    // Add default props here
  };

  it("should render successfully", () => {
    render(<{ComponentName} {...defaultProps} />);
    
    expect(screen.getByText("{ComponentName}")).toBeInTheDocument();
  });

  it("should match snapshot", () => {
    const { container } = render(<{ComponentName} {...defaultProps} />);
    
    expect(container.firstChild).toMatchSnapshot();
  });

  // Add more tests here
  // it("should handle user interaction", () => { ... });
  // it("should render with custom props", () => { ... });
});
```

### Container Component Test (`{ComponentName}Container.test.tsx`) – Only with `--container` and `--test`

```tsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect, vi } from "vitest";
import {ComponentName}Container from "./{ComponentName}Container";

// Mock child component if needed
vi.mock("./{ComponentName}", () => ({
  default: vi.fn(() => <div data-testid="{ComponentName}-mock">{ComponentName} Mock</div>),
}));

describe("{ComponentName}Container", () => {
  it("should render successfully", () => {
    render(<{ComponentName}Container />);
    
    expect(screen.getByTestId("{ComponentName}-mock")).toBeInTheDocument();
  });

  it("should pass correct props to presentation component", () => {
    const { default: {ComponentName}Mock } = require("./{ComponentName}");
    
    render(<{ComponentName}Container />);
    
    expect({ComponentName}Mock).toHaveBeenCalledWith(
      expect.objectContaining({
        // Verify props passed to the presentation component
      }),
      expect.anything()
    );
  });

  // Add more tests for business logic
  // it("should fetch data on mount", async () => { ... });
  // it("should handle state updates correctly", () => { ... });
});
```

### Alternative: Using Jest instead of Vitest

If the project uses **Jest**, replace:
```tsx
import { describe, it, expect, vi } from "vitest";
```

With:
```tsx
import { describe, it, expect, jest } from "@jest/globals";
// or just rely on global Jest functions
```

And replace `vi.mock()` with `jest.mock()`.

---

## Design Principles

### ✅ DO:
1. Use **functional components** (no class components)
2. Avoid `React.FC` type annotation
3. Keep **Presentation components pure** (no business logic, state, or side effects)
4. Put **all logic in Container components** (hooks, data fetching, state, event handlers)
5. Use descriptive prop names
6. Export types for component props
7. Write tests that focus on **behavior**, not implementation details
8. Use **Testing Library queries** (getByRole, getByLabelText, etc.)
9. Mock external dependencies in Container tests

### ❌ DON'T:
1. Mix business logic with presentation
2. Use inline styles (use CSS modules or styled-components)
3. Create deeply nested component structures
4. Skip TypeScript type definitions
5. Create files outside the target path without confirmation
6. Test implementation details (internal state, private methods)
7. Use `getByTestId` unless absolutely necessary

---

## Execution Steps

1. **Parse arguments** from `$ARGUMENTS`
2. **Validate** ComponentName (PascalCase, alphanumeric)
3. **Validate flag compatibility**:
   - If `--test-path` is provided but `--test` is not → show error
4. **Determine component path**:
   - Use `--path` if provided
   - Otherwise use `{currentPath}/src/components/`
5. **Determine test path** (if `--test` is present):
   - If `--test-path` is provided → use that path
   - Otherwise use same folder as component
6. **Check folder existence**:
   - If missing and `--force` → create automatically
   - If missing and no `--force` → prompt user
   - If exists → proceed
7. **Create component folder**: `{componentPath}/{ComponentName}/`
8. **Create test folder** (if `--test` and custom path): `{testPath}/`
9. **Generate component files**:
   - Always: `{ComponentName}.tsx`, `index.ts`
   - If `--container`: add `{ComponentName}Container.tsx`
10. **Generate test files** (if `--test`):
    - Always: `{ComponentName}.test.tsx`
    - If `--container`: add `{ComponentName}Container.test.tsx`
    - Adjust import paths based on test location
11. **Confirm success**:
    ```
    ✅ Component "{ComponentName}" created successfully!
    
    📁 Component location: {componentPath}/{ComponentName}/
    📄 Component files:
       - {ComponentName}.tsx
       - {ComponentName}Container.tsx (if --container)
       - index.ts
    
    📁 Test location: {testPath}/
    🧪 Test files:
       - {ComponentName}.test.tsx
       - {ComponentName}Container.test.tsx (if --container)
    ```

---

## Error Handling

### Invalid component name:
```
❌ Error: Component name must be in PascalCase
Example: /component UserProfile --container
```

### Missing required argument:
```
❌ Error: Component name is required
Usage: /component <ComponentName> [--container] [--test] [--path=<path>] [--test-path=<path>] [--force]
```

### Test path without test flag:
```
❌ Error: --test-path requires --test flag
Example: /component Button --test --test-path=./tests/
```

### Path does not exist (without --force):
```
⚠️  Warning: Target path does not exist: {targetPath}
Use --force to create it automatically, or choose a different path.
```

### Component already exists:
```
❌ Error: Component "{ComponentName}" already exists at {targetPath}
Would you like to overwrite it? (y/n)
```

---

## Advanced Usage

### Custom component libraries:
```bash
# Create a design system component with tests
/component Button --path=./packages/ui/src/ --container --test

# Create with tests in a separate folder
/component UserDashboard --path=./src/features/users/ --container --test --test-path=./src/__tests__/features/users/
```

### Integration with state management:
```tsx
// In {ComponentName}Container.tsx
import { useAppDispatch, useAppSelector } from "@/store/hooks";
import { fetchUserData } from "@/store/userSlice";

const UserProfileContainer = () => {
  const dispatch = useAppDispatch();
  const user = useAppSelector(state => state.user);
  
  useEffect(() => {
    dispatch(fetchUserData());
  }, [dispatch]);
  
  return <UserProfile user={user} />;
};
```

### Testing with Redux:
```tsx
// In {ComponentName}Container.test.tsx
import { render, screen } from "@testing-library/react";
import { Provider } from "react-redux";
import { configureStore } from "@reduxjs/toolkit";
import UserProfileContainer from "./UserProfileContainer";

const mockStore = configureStore({
  reducer: {
    user: (state = { name: "John" }) => state,
  },
});

describe("UserProfileContainer", () => {
  it("should fetch and display user data", () => {
    render(
      <Provider store={mockStore}>
        <UserProfileContainer />
      </Provider>
    );
    
    expect(screen.getByText("John")).toBeInTheDocument();
  });
});
```

---

## Testing Best Practices

### 1. **Presentation Component Tests**
Focus on:
- ✅ Rendering with different props
- ✅ Conditional rendering
- ✅ User interactions (clicks, inputs)
- ✅ Accessibility (ARIA roles, labels)
- ❌ Avoid testing styling details

### 2. **Container Component Tests**
Focus on:
- ✅ Data fetching logic
- ✅ State management
- ✅ Side effects (useEffect)
- ✅ Props passed to presentation component
- ❌ Avoid testing the presentation component again

### 3. **Common Testing Patterns**

**Test user interactions:**
```tsx
import { render, screen, fireEvent } from "@testing-library/react";

it("should call onClick when button is clicked", () => {
  const handleClick = vi.fn();
  render(<Button onClick={handleClick} />);
  
  fireEvent.click(screen.getByRole("button"));
  expect(handleClick).toHaveBeenCalledTimes(1);
});
```

**Test async operations:**
```tsx
import { render, screen, waitFor } from "@testing-library/react";

it("should display user data after loading", async () => {
  render(<UserProfileContainer />);
  
  await waitFor(() => {
    expect(screen.getByText("John Doe")).toBeInTheDocument();
  });
});
```

**Test accessibility:**
```tsx
it("should be accessible", () => {
  render(<Button>Click me</Button>);
  
  const button = screen.getByRole("button", { name: /click me/i });
  expect(button).toBeInTheDocument();
});
```

---

## Test Configuration Requirements

This command assumes your project has the following setup:

### Vitest (recommended):
```json
// package.json
{
  "devDependencies": {
    "@testing-library/react": "^14.0.0",
    "@testing-library/jest-dom": "^6.1.0",
    "@testing-library/user-event": "^14.5.0",
    "vitest": "^1.0.0",
    "jsdom": "^23.0.0"
  }
}
```

```ts
// vitest.config.ts
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  test: {
    environment: "jsdom",
    setupFiles: ["./src/test/setup.ts"],
    globals: true,
  },
});
```

### Jest (alternative):
```json
// package.json
{
  "devDependencies": {
    "@testing-library/react": "^14.0.0",
    "@testing-library/jest-dom": "^6.1.0",
    "jest": "^29.0.0",
    "jest-environment-jsdom": "^29.0.0"
  }
}
```

---

## Future Enhancements

- [x] ✅ `--test`: Generate test files alongside component
- [x] ✅ `--test-path`: Custom location for test files
- [ ] `--story`: Generate Storybook story
- [ ] `--style=<css|scss|styled>`: Choose styling approach
- [ ] `--memo`: Wrap component with React.memo
- [ ] `--lazy`: Create lazy-loaded component
- [ ] `--e2e`: Generate Playwright/Cypress E2E tests
