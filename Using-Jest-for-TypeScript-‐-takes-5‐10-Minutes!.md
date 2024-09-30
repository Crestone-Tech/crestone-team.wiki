### Step 1: Create a TypeScript Function

Let's create a simple function that adds two numbers together.

**create file `./math.ts`:**
```typescript
export const add = (a: number, b: number): number => {
    return a + b;
};
```

### Step 2: Write a Test Case

Now, let's create a test file to test the `add` function.

**create file `./test/math.test.ts`:**
```typescript
import { add } from './math';

describe('add function', () => {
    it('should return the sum of two numbers', () => {
        expect(add(1, 2)).toBe(3);
        expect(add(-1, 1)).toBe(0);
        expect(add(0, 0)).toBe(0);
        expect(add(2.5, 2.5)).toBe(5);
    });

    it('should handle large numbers', () => {
        expect(add(1e10, 1e10)).toBe(2e10);
    });
});
```

### Step 3: Configure Jest

Make sure you have Jest set up in your project. If you haven't done this yet, you can install Jest and its TypeScript support with:

```bash
npm install --save-dev jest ts-jest @types/jest
```

Then create a configuration file for Jest:

**create file `./jest.config.js`:**
```javascript
module.exports = {
    preset: 'ts-jest',
    testEnvironment: 'node',
};
```

### Step 4: Run the Tests

You can run your tests using the following command:

```bash
npx jest
```

### Summary

This setup demonstrates how to write a basic TypeScript function and test it using Jest. You can expand on this by adding more complex logic and corresponding tests. Let me know if you need help with anything else!