---
description: Generate unit tests for existing React components by analyzing their structure and props
model: opencode/grok-code
---

Generate unit tests for **existing React components** by analyzing their structure, props, and behavior.

## Usage

```
/test-component <ComponentName1> [ComponentName2] [...] [--path=<relativePath>] [--test-path=<relativePath>] [--force] [--container]
```

## Arguments

### Required
- **ComponentName**: One or more component names in PascalCase (e.g., `Button`, `UserProfile Card Modal`)

### Optional Flags
- `--path=<relativePath>`: Override the default component search path (default: `./src/components/`)
- `--test-path=<relativePath>`: Override the default test output path (default: same folder as component)
- `--force`: Overwrite existing test files without prompting
- `--container`: Also generate tests for Container components if they exist

---

## Examples

```bash
# Generate test for a single component
/test-component Button

# Generate tests for multiple components
/test-component Button Card Modal

# Generate tests including Container components
/test-component UserProfile --container

# Generate tests in a custom location
/test-component Button --test-path=./src/__tests__/components/

# Search components in a custom path
/test-component Dashboard --path=./src/features/dashboard/components/

# Force overwrite existing tests
/test-component Button Card --force
```

---

## Argument Parsing

**Input**: `$ARGUMENTS` contains the full argument string.

**Parsing logic**:
1. Split `$ARGUMENTS` by spaces
2. All non-flag arguments = Component names (required, must be PascalCase)
3. Parse flags:
   - If `--path=<value>` is present → search components in custom path
   - If `--test-path=<value>` is present → output tests to custom path
   - If `--force` is present → overwrite without confirmation
   - If `--container` is present → also generate Container tests

**Validation**:
- At least one ComponentName is required
- ComponentNames must be in PascalCase (starts with uppercase, no spaces, alphanumeric)
- Components must exist in the specified path

**Example parsing**:
```
Input: "Button Card --container --test-path=./src/__tests__/"
→ ComponentNames: ["Button", "Card"]
→ includeContainer: true
→ componentPath: "./src/components/"
→ testPath: "./src/__tests__/"
→ force: false
```

---

## Execution Flow

### Phase 1: Discovery

For each ComponentName:

1. **Locate component folder**: `{componentPath}/{ComponentName}/`
2. **Find component files**:
   - Presentation: `{ComponentName}.tsx` or `{ComponentName}.jsx`
   - Container (if `--container`): `{ComponentName}Container.tsx` or `{ComponentName}Container.jsx`
3. **Validate existence**:
   - If component not found → show error and skip
   - If found → proceed to analysis

### Phase 2: Analysis

For each component file found:

1. **Read the component file** using the Read tool
2. **Extract**:
   - Props interface/type definition
   - Default props (if any)
   - Hooks used (useState, useEffect, custom hooks)
   - Event handlers
   - Conditional rendering logic
   - Children/slot patterns
   - Context dependencies
3. **Identify test scenarios**:
   - Basic rendering
   - Props variations
   - User interactions (clicks, inputs, etc.)
   - Conditional rendering states
   - Edge cases (empty props, null values, etc.)

### Phase 3: Test Generation

For each analyzed component:

1. **Determine test file location**:
   - Default: `{componentPath}/{ComponentName}/{ComponentName}.test.tsx`
   - Custom: `{testPath}/{ComponentName}.test.tsx`

2. **Check existing tests**:
   - If exists and no `--force` → prompt user
   - If exists and `--force` → overwrite
   - If not exists → create

3. **Generate test file** following these templates:

---

## Test Templates

### Presentation Component Test (`{ComponentName}.test.tsx`)

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect, vi } from "vitest";
import {ComponentName} from "./{ComponentName}";
import type { {ComponentName}Props } from "./{ComponentName}";

describe("{ComponentName}", () => {
  // Default props for testing
  const defaultProps: {ComponentName}Props = {
    // Props extracted from component analysis
  };

  // Helper to render with props
  const renderComponent = (props: Partial<{ComponentName}Props> = {}) => {
    return render(<{ComponentName} {...defaultProps} {...props} />);
  };

  describe("Rendering", () => {
    it("should render successfully with default props", () => {
      renderComponent();
      
      // Assertions based on component analysis
      expect(screen.getByRole("...")).toBeInTheDocument();
    });

    it("should match snapshot", () => {
      const { container } = renderComponent();
      
      expect(container.firstChild).toMatchSnapshot();
    });
  });

  describe("Props", () => {
    // Tests for each prop based on analysis
    it("should render with custom prop value", () => {
      renderComponent({ propName: "customValue" });
      
      expect(screen.getByText("customValue")).toBeInTheDocument();
    });
  });

  describe("User Interactions", () => {
    // Tests for event handlers found in component
    it("should handle click event", async () => {
      const handleClick = vi.fn();
      renderComponent({ onClick: handleClick });
      
      await userEvent.click(screen.getByRole("button"));
      
      expect(handleClick).toHaveBeenCalledTimes(1);
    });
  });

  describe("Edge Cases", () => {
    it("should handle empty/null props gracefully", () => {
      // Edge case tests
    });
  });
});
```

### Container Component Test (`{ComponentName}Container.test.tsx`)

```tsx
import { render, screen, waitFor } from "@testing-library/react";
import { describe, it, expect, vi, beforeEach } from "vitest";
import {ComponentName}Container from "./{ComponentName}Container";

// Mock the presentation component
vi.mock("./{ComponentName}", () => ({
  default: vi.fn(({ ...props }) => (
    <div data-testid="{ComponentName}-mock" data-props={JSON.stringify(props)}>
      {ComponentName} Mock
    </div>
  )),
}));

// Mock hooks/contexts if needed
// vi.mock("@/hooks/useCustomHook", () => ({
//   useCustomHook: vi.fn(() => ({ data: mockData })),
// }));

describe("{ComponentName}Container", () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  describe("Rendering", () => {
    it("should render the presentation component", () => {
      render(<{ComponentName}Container />);
      
      expect(screen.getByTestId("{ComponentName}-mock")).toBeInTheDocument();
    });
  });

  describe("Props Passing", () => {
    it("should pass correct props to presentation component", () => {
      const { default: MockComponent } = require("./{ComponentName}");
      
      render(<{ComponentName}Container />);
      
      expect(MockComponent).toHaveBeenCalledWith(
        expect.objectContaining({
          // Expected props based on analysis
        }),
        expect.anything()
      );
    });
  });

  describe("Business Logic", () => {
    // Tests for hooks, data fetching, state management
    it("should handle state updates correctly", async () => {
      // Test state logic
    });

    it("should fetch data on mount", async () => {
      // Test useEffect / data fetching
    });
  });

  describe("Error Handling", () => {
    it("should handle errors gracefully", async () => {
      // Test error scenarios
    });
  });
});
```

---

## Import Path Calculation

When `--test-path` places tests in a different location:

1. Calculate relative path from test file to component
2. Update imports accordingly

**Example**:
- Component: `./src/components/Button/Button.tsx`
- Test: `./src/__tests__/components/Button.test.tsx`
- Import: `import Button from "../../components/Button/Button";`

---

## Analysis Techniques

### Props Extraction

Look for these patterns:

```tsx
// Type definition
type ButtonProps = { ... }
interface ButtonProps { ... }
export type ButtonProps = { ... }

// Props destructuring
const Button = ({ label, onClick, disabled }: ButtonProps) => { ... }
const Button = (props: ButtonProps) => { ... }
```

### Event Handlers

Look for these patterns:

```tsx
onClick, onSubmit, onChange, onFocus, onBlur, onKeyDown, onKeyUp, onMouseEnter, onMouseLeave
```

### Hooks Usage

Detect and note:

```tsx
useState, useEffect, useContext, useReducer, useMemo, useCallback, useRef
// Custom hooks: useAuth, useFetch, useForm, etc.
```

### Conditional Rendering

Look for:

```tsx
{condition && <Component />}
{condition ? <A /> : <B />}
if (loading) return <Loader />
```

---

## Error Handling

### Component not found:
```
❌ Error: Component "ComponentName" not found at {searchPath}

Searched locations:
  - {searchPath}/ComponentName/ComponentName.tsx
  - {searchPath}/ComponentName/ComponentName.jsx
  - {searchPath}/ComponentName.tsx
  - {searchPath}/ComponentName.jsx

Tip: Use --path=<path> to specify a custom component location
```

### Invalid component name:
```
❌ Error: Invalid component name "componentname"
Component names must be in PascalCase (e.g., Button, UserProfile)
```

### No components specified:
```
❌ Error: No components specified
Usage: /test-component <ComponentName1> [ComponentName2] [...] [options]
Example: /test-component Button Card --container
```

### Test file already exists (without --force):
```
⚠️  Test file already exists: {testPath}

Options:
1. Overwrite existing test file
2. Skip this component
3. Cancel operation

Choose an option (1/2/3): 
```

---

## Success Output

```
✅ Tests generated successfully!

📁 Components analyzed: 3
📄 Test files created:

  ✓ Button
    └── ./src/components/Button/Button.test.tsx
    └── ./src/components/Button/ButtonContainer.test.tsx (--container)
    
  ✓ Card  
    └── ./src/components/Card/Card.test.tsx
    
  ✓ Modal
    └── ./src/components/Modal/Modal.test.tsx

🧪 Run tests with: npm test -- --watch
```

---

## Testing Framework Detection

Before generating tests, detect the project's testing framework:

1. Check `package.json` for:
   - `vitest` → Use Vitest imports
   - `jest` → Use Jest imports
   - `@testing-library/react` → Use RTL patterns

2. Check for config files:
   - `vitest.config.ts` → Vitest
   - `jest.config.js` → Jest

3. Default to Vitest if unclear

### Vitest imports:
```tsx
import { describe, it, expect, vi, beforeEach } from "vitest";
```

### Jest imports:
```tsx
// Jest globals are typically available without imports
// Or use:
import { jest } from "@jest/globals";
```

---

## Best Practices Applied

### DO:
- ✅ Use `screen` queries from Testing Library
- ✅ Prefer `userEvent` over `fireEvent`
- ✅ Test behavior, not implementation
- ✅ Use meaningful test descriptions
- ✅ Group related tests with `describe`
- ✅ Create helper functions for repeated setup
- ✅ Mock external dependencies at boundaries

### DON'T:
- ❌ Test implementation details
- ❌ Use `getByTestId` unless necessary
- ❌ Create brittle tests tied to DOM structure
- ❌ Skip error case testing
- ❌ Use `any` type in TypeScript tests

---

## Integration with unit-test-engineer Agent

This command can be invoked by the `unit-test-engineer` agent when:
- User asks to create tests for existing components
- Multiple components need test coverage
- Batch test generation is needed

The agent will use the `slashcommand` tool:
```typescript
slashcommand({ command: "/test-component Button Card --container" })
```
