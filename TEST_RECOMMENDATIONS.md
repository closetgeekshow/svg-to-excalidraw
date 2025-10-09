# Test Recommendations for svg-to-excalidraw

## Overview
This document outlines a comprehensive testing strategy for the svg-to-excalidraw library. Currently, the project has no automated tests, making this a high-priority contribution area.

---

## Test Framework Recommendation

### Recommended: **Vitest** or **Jest**

**Vitest** (Recommended):
- Fast, modern test runner built on Vite
- Native ESM support
- Compatible with Jest API
- Better TypeScript support out of the box
- Faster execution

**Jest** (Alternative):
- More mature ecosystem
- Wider community adoption
- More plugins and integrations available

### Setup Requirements
```json
{
  "devDependencies": {
    "vitest": "^1.0.0",
    "@vitest/ui": "^1.0.0",
    "jsdom": "^23.0.0",  // For DOM testing
    "@types/node": "^20.0.0"
  }
}
```

Add to `package.json` scripts:
```json
{
  "test:unit": "vitest run",
  "test:watch": "vitest",
  "test:ui": "vitest --ui",
  "test:coverage": "vitest run --coverage"
}
```

---

## Test Structure

```
tests/
├── unit/
│   ├── attributes.test.ts
│   ├── transform.test.ts
│   ├── utils.test.ts
│   ├── elements/
│   │   ├── ExcalidrawElement.test.ts
│   │   ├── ExcalidrawScene.test.ts
│   │   └── Group.test.ts
│   └── walker/
│       ├── circle.test.ts
│       ├── rect.test.ts
│       ├── ellipse.test.ts
│       ├── path.test.ts
│       ├── polygon.test.ts
│       ├── polyline.test.ts
│       ├── group.test.ts
│       └── use.test.ts
├── integration/
│   ├── simple-shapes.test.ts
│   ├── complex-paths.test.ts
│   ├── nested-groups.test.ts
│   ├── transforms.test.ts
│   └── real-world-svgs.test.ts
├── fixtures/
│   ├── svgs/
│   │   ├── simple-rect.svg
│   │   ├── circle-with-transform.svg
│   │   ├── nested-groups.svg
│   │   └── ...
│   └── expected/
│       ├── simple-rect.json
│       └── ...
└── helpers/
    ├── svg-builder.ts
    └── assertions.ts
```

---

## Unit Tests

### 1. Attribute Parsing (`attributes.test.ts`)

**Test: `presAttrsToElementValues()`**
- ✅ Extract stroke color from element
- ✅ Extract fill color from element
- ✅ Handle stroke-opacity correctly
- ✅ Handle fill-opacity correctly
- ✅ Handle combined opacity attribute
- ✅ Convert "none" fill to transparent
- ✅ Parse stroke-width as number
- ✅ Handle missing attributes with defaults
- ✅ Handle hex colors (#FF0000)
- ✅ Handle rgb/rgba colors
- ✅ Handle named colors (red, blue, etc.)
- ✅ Combine stroke + stroke-opacity into single color

**Test: `filterAttrsToElementValues()`**
- ✅ Extract x, y, width, height when present
- ✅ Return empty object when attributes missing
- ✅ Parse numeric values correctly
- ✅ Handle zero values

**Test: `pointsAttrToPoints()`**
- ✅ Parse space-separated point pairs
- ✅ Parse comma-separated coordinates
- ✅ Handle mixed whitespace
- ✅ Return empty array for missing points attribute
- ✅ Handle malformed points gracefully

**Test: `hexWithAlpha()`**
- ✅ Convert hex color with alpha to rgba
- ✅ Handle alpha = 0 (fully transparent)
- ✅ Handle alpha = 1 (fully opaque)
- ✅ Handle fractional alpha values

---

### 2. Transform Calculations (`transform.test.ts`)

**Test: `svgTransformToCSSTransform()`**
- ✅ Convert translate(x, y) to CSS format
- ✅ Convert rotate(angle) to CSS format
- ✅ Convert scale(x, y) to CSS format
- ✅ Convert matrix(a,b,c,d,e,f) to CSS format
- ✅ Handle multiple transforms in sequence
- ✅ Handle unitless values (SVG style)
- ✅ Add default units (deg, px) correctly
- ✅ Handle rotate with x,y center point (limit to angle only)
- ✅ Handle skewX and skewY

**Test: `createDOMMatrixFromSVGStr()`**
- ✅ Create valid DOMMatrix from SVG transform
- ✅ Handle empty transform string
- ✅ Handle invalid transform string

**Test: `getElementMatrix()`**
- ✅ Return identity matrix for no transform
- ✅ Extract transform from element attribute
- ✅ Convert to mat4 format correctly

**Test: `getTransformMatrix()`**
- ✅ Accumulate transforms from parent groups
- ✅ Apply element transform last
- ✅ Handle empty groups array
- ✅ Multiply matrices in correct order

**Test: `transformPoints()`**
- ✅ Apply translation to points
- ✅ Apply rotation to points
- ✅ Apply scaling to points
- ✅ Apply combined transforms correctly
- ✅ Handle empty points array

---

### 3. Utility Functions (`utils.test.ts`)

**Test: `randomInteger()`**
- ✅ Return integer value
- ✅ Return positive number
- ✅ Return different values on multiple calls
- ✅ Return value within expected range (0 to 2^31)

**Test: `randomId()`**
- ✅ Return non-empty string
- ✅ Return unique IDs on multiple calls
- ✅ Return nanoid format (URL-safe characters)

**Test: `safeNumber()`**
- ✅ Round to 2 decimal places
- ✅ Handle integers (no change)
- ✅ Handle very small decimals
- ✅ Handle negative numbers

**Test: `dimensionsFromPoints()`**
- ✅ Calculate width from min/max x coordinates
- ✅ Calculate height from min/max y coordinates
- ✅ Handle single point (width/height = 0)
- ✅ Handle negative coordinates
- ✅ Handle points at origin

**Test: `getWindingOrder()`**
- ✅ Detect clockwise winding
- ✅ Detect counterclockwise winding
- ✅ Handle square/rectangle
- ✅ Handle triangle
- ✅ Handle complex polygon

---

### 4. Element Factories (`elements/ExcalidrawElement.test.ts`)

**Test: `createExElement()`**
- ✅ Generate unique ID
- ✅ Set default values for all properties
- ✅ Generate random seed
- ✅ Initialize empty groupIds array
- ✅ Set isDeleted to false
- ✅ Set default colors (black)
- ✅ Set default dimensions (0)

**Test: `createExRect()`**
- ✅ Include all base element properties
- ✅ Set type to "rectangle"

**Test: `createExEllipse()`**
- ✅ Include all base element properties
- ✅ Set type to "ellipse"

**Test: `createExLine()`**
- ✅ Include all base element properties
- ✅ Set type to "line"
- ✅ Initialize empty points array

**Test: `createExDraw()`**
- ✅ Include all base element properties
- ✅ Set type to "draw"
- ✅ Initialize empty points array

---

### 5. Scene Management (`elements/ExcalidrawScene.test.ts`)

**Test: `ExcalidrawScene` constructor**
- ✅ Initialize with empty elements array
- ✅ Initialize with provided elements
- ✅ Set correct type ("excalidraw")
- ✅ Set correct version (2)
- ✅ Set correct source URL

**Test: `toExJSON()`**
- ✅ Return object with all scene properties
- ✅ Include elements array
- ✅ Deep clone elements (not references)
- ✅ Preserve element properties

---

### 6. Group Handling (`elements/Group.test.ts`)

**Test: `Group` constructor**
- ✅ Generate unique ID
- ✅ Store element reference
- ✅ Different groups have different IDs

**Test: `getGroupAttrs()`**
- ✅ Merge attributes from multiple groups
- ✅ Later groups override earlier ones
- ✅ Return empty object for empty groups array
- ✅ Extract presentation attributes correctly

---

### 7. Walker Functions (`walker/*.test.ts`)

**Test: `createTreeWalker()`**
- ✅ Create valid TreeWalker
- ✅ Accept supported tags
- ✅ Reject unsupported tags
- ✅ Filter correctly

**Test: Circle walker**
- ✅ Convert circle to ellipse element
- ✅ Calculate correct position (cx - r, cy - r)
- ✅ Calculate correct dimensions (2r x 2r)
- ✅ Apply transforms correctly
- ✅ Extract presentation attributes
- ✅ Set groupIds from parent groups

**Test: Ellipse walker**
- ✅ Convert ellipse to Excalidraw ellipse
- ✅ Calculate correct position (cx - rx, cy - ry)
- ✅ Calculate correct dimensions (2rx x 2ry)
- ✅ Apply transforms correctly
- ✅ Extract presentation attributes

**Test: Rectangle walker**
- ✅ Convert rect to Excalidraw rectangle
- ✅ Use x, y, width, height directly
- ✅ Apply transforms correctly
- ✅ Detect rounded corners (rx/ry)
- ✅ Set strokeSharpness based on rounded corners
- ✅ Extract presentation attributes

**Test: Polygon walker**
- ✅ Convert polygon to line element
- ✅ Parse points attribute
- ✅ Close path (add first point at end)
- ✅ Convert to relative coordinates
- ✅ Apply transforms to points
- ✅ Calculate correct dimensions

**Test: Polyline walker**
- ✅ Convert polyline to line element
- ✅ Parse points attribute
- ✅ Close path if fill is set
- ✅ Don't close path if fill="none"
- ✅ Convert to relative coordinates
- ✅ Apply transforms to points

**Test: Path walker**
- ✅ Convert path to draw elements
- ✅ Sample points along path
- ✅ Handle fill-rule="nonzero"
- ✅ Handle fill-rule="evenodd"
- ✅ Detect winding order for holes
- ✅ Create white-filled elements for holes
- ✅ Group multiple sub-paths
- ✅ Apply transforms to points

**Test: Group walker**
- ✅ Create new group context
- ✅ Process children with group in stack
- ✅ Continue to siblings after group
- ✅ Propagate group attributes to children

**Test: Use walker**
- ✅ Resolve href reference
- ✅ Resolve xlink:href reference
- ✅ Clone referenced element
- ✅ Merge attributes correctly
- ✅ Override x, y, width, height from use element
- ✅ Apply other attributes only if not on definition
- ✅ Throw error for missing href
- ✅ Throw error for missing definition

---

## Integration Tests

### 1. Simple Shapes (`simple-shapes.test.ts`)

**Test: Single rectangle**
- ✅ Convert basic rect to Excalidraw format
- ✅ Preserve dimensions
- ✅ Preserve colors
- ✅ Generate valid JSON

**Test: Single circle**
- ✅ Convert to ellipse with equal width/height
- ✅ Calculate correct position

**Test: Multiple shapes**
- ✅ Convert all shapes in SVG
- ✅ Maintain correct order
- ✅ Each element has unique ID

**Test: Shapes with styles**
- ✅ Apply inline styles
- ✅ Apply presentation attributes
- ✅ Handle stroke and fill

---

### 2. Complex Paths (`complex-paths.test.ts`)

**Test: Simple path**
- ✅ Convert basic path commands
- ✅ Sample points correctly
- ✅ Create draw element

**Test: Path with holes**
- ✅ Detect outer path
- ✅ Detect inner holes
- ✅ Create multiple elements
- ✅ Group elements together
- ✅ Fill holes with white

**Test: Path with curves**
- ✅ Sample bezier curves
- ✅ Sample quadratic curves
- ✅ Maintain smooth appearance

---

### 3. Nested Groups (`nested-groups.test.ts`)

**Test: Single level group**
- ✅ Apply group attributes to children
- ✅ Propagate groupIds

**Test: Nested groups**
- ✅ Accumulate transforms from all levels
- ✅ Merge attributes from all levels
- ✅ Maintain correct groupIds order

**Test: Group with mixed elements**
- ✅ Process all child types
- ✅ Apply group context to each

---

### 4. Transforms (`transforms.test.ts`)

**Test: Single translate**
- ✅ Move element to correct position
- ✅ Preserve dimensions

**Test: Single rotate**
- ✅ Rotate element correctly
- ✅ Handle rotation around origin

**Test: Single scale**
- ✅ Scale dimensions correctly
- ✅ Scale position correctly

**Test: Combined transforms**
- ✅ Apply in correct order
- ✅ Accumulate correctly

**Test: Nested transforms**
- ✅ Multiply parent and child transforms
- ✅ Apply to final coordinates

---

### 5. Real-World SVGs (`real-world-svgs.test.ts`)

**Test: Logo SVG**
- ✅ Convert without errors
- ✅ Preserve visual appearance
- ✅ Handle complex paths

**Test: Icon set**
- ✅ Convert multiple icons
- ✅ Handle various element types
- ✅ Maintain proportions

**Test: Illustration**
- ✅ Handle large number of elements
- ✅ Process nested groups
- ✅ Apply complex transforms

---

## Edge Cases & Error Handling

### 1. Invalid Input

**Test: Malformed SVG**
- ✅ Return hasErrors: true
- ✅ Include error elements
- ✅ Don't throw exception

**Test: Empty string**
- ✅ Handle gracefully
- ✅ Return appropriate error

**Test: Non-SVG XML**
- ✅ Detect parsing errors
- ✅ Return error state

**Test: Null/undefined input**
- ✅ Handle gracefully (if applicable)

---

### 2. Missing Attributes

**Test: Element without dimensions**
- ✅ Use default values (0)
- ✅ Don't crash

**Test: Element without colors**
- ✅ Use default colors
- ✅ Create valid element

**Test: Path without d attribute**
- ✅ Handle gracefully
- ✅ Skip or create empty element

---

### 3. Extreme Values

**Test: Very large coordinates**
- ✅ Handle large numbers
- ✅ Don't overflow

**Test: Very small dimensions**
- ✅ Handle near-zero values
- ✅ Preserve precision

**Test: Negative dimensions**
- ✅ Handle correctly
- ✅ Convert to positive if needed

**Test: Zero dimensions**
- ✅ Create valid element
- ✅ Don't divide by zero

---

### 4. Unsupported Features

**Test: Unsupported elements (text, image)**
- ✅ Skip gracefully
- ✅ Continue processing other elements
- ✅ Don't crash

**Test: Gradients**
- ✅ Fallback to solid color
- ✅ Don't crash

**Test: Filters**
- ✅ Ignore filters
- ✅ Process element without filter

**Test: Patterns**
- ✅ Fallback to solid color
- ✅ Don't crash

---

### 5. Special Cases

**Test: Empty SVG**
- ✅ Return empty elements array
- ✅ Valid Excalidraw JSON

**Test: SVG with only defs**
- ✅ Return empty elements array
- ✅ Don't process defs as visible elements

**Test: Circular use references**
- ✅ Detect and prevent infinite loop
- ✅ Return error or skip

**Test: Missing use reference**
- ✅ Throw descriptive error
- ✅ Include reference ID in error

---

## Snapshot Testing

### Visual Regression Tests

**Recommended approach:**
1. Convert SVG to Excalidraw JSON
2. Render both in canvas/image
3. Compare pixel differences
4. Store snapshots in `tests/snapshots/`

**Test cases:**
- ✅ Simple shapes match visually
- ✅ Complex paths match visually
- ✅ Transforms applied correctly
- ✅ Colors match (within tolerance)
- ✅ Dimensions match (within tolerance)

---

## Performance Tests

### Benchmarks

**Test: Small SVG (< 10 elements)**
- ✅ Convert in < 10ms
- ✅ Memory usage reasonable

**Test: Medium SVG (10-100 elements)**
- ✅ Convert in < 100ms
- ✅ Linear time complexity

**Test: Large SVG (100-1000 elements)**
- ✅ Convert in < 1s
- ✅ Don't exhaust memory

**Test: Very large SVG (1000+ elements)**
- ✅ Complete without timeout
- ✅ Provide progress feedback (if applicable)

---

## Test Helpers & Utilities

### SVG Builder (`helpers/svg-builder.ts`)

Helper to programmatically create test SVGs:

```typescript
class SVGBuilder {
  rect(x, y, width, height, attrs?): SVGBuilder
  circle(cx, cy, r, attrs?): SVGBuilder
  ellipse(cx, cy, rx, ry, attrs?): SVGBuilder
  path(d, attrs?): SVGBuilder
  group(children, attrs?): SVGBuilder
  toString(): string
}
```

### Custom Assertions (`helpers/assertions.ts`)

```typescript
expect.extend({
  toBeValidExcalidrawElement(element)
  toHaveValidId(element)
  toHaveValidColors(element)
  toMatchSVGDimensions(element, svg)
})
```

---

## Coverage Goals

**Target coverage:**
- Overall: 80%+
- Critical paths (parser, walker): 90%+
- Utilities: 85%+
- Edge cases: 70%+

**Coverage reports:**
```bash
yarn test:coverage
```

View in `coverage/index.html`

---

## Continuous Integration

### GitHub Actions Workflow

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: yarn install
      - run: yarn test:unit
      - run: yarn test:coverage
      - uses: codecov/codecov-action@v3
```

---

## Priority Order

### Phase 1: Foundation (High Priority)
1. Set up test framework (Vitest/Jest)
2. Unit tests for utilities
3. Unit tests for attributes
4. Unit tests for transforms
5. Unit tests for element factories

### Phase 2: Core Functionality (High Priority)
1. Integration tests for simple shapes
2. Walker tests for basic elements (rect, circle, ellipse)
3. Parser tests for valid SVG
4. Error handling tests

### Phase 3: Advanced Features (Medium Priority)
1. Walker tests for complex elements (path, polygon)
2. Group and nesting tests
3. Transform accumulation tests
4. Use element tests

### Phase 4: Polish (Lower Priority)
1. Real-world SVG tests
2. Performance benchmarks
3. Visual regression tests
4. Edge case coverage

---

## Getting Started

### Quick Start for Contributors

1. **Install test framework:**
   ```bash
   yarn add -D vitest @vitest/ui jsdom
   ```

2. **Create first test file:**
   ```typescript
   // tests/unit/utils.test.ts
   import { describe, it, expect } from 'vitest';
   import { dimensionsFromPoints } from '../../src/utils';

   describe('dimensionsFromPoints', () => {
     it('calculates width and height from points', () => {
       const points = [[0, 0], [10, 0], [10, 5], [0, 5]];
       const [width, height] = dimensionsFromPoints(points);
       expect(width).toBe(10);
       expect(height).toBe(5);
     });
   });
   ```

3. **Run tests:**
   ```bash
   yarn test:unit
   ```

4. **Add more tests incrementally**

---

## Resources

- [Vitest Documentation](https://vitest.dev/)
- [Jest Documentation](https://jestjs.io/)
- [Testing Library](https://testing-library.com/)
- [SVG Specification](https://www.w3.org/TR/SVG2/)

---

## Contributing Tests

When adding tests:
1. Follow existing patterns
2. Use descriptive test names
3. Test one thing per test
4. Include edge cases
5. Add comments for complex scenarios
6. Keep tests fast (< 100ms each)
7. Mock external dependencies
8. Use fixtures for complex data

---

*This document provides a comprehensive testing roadmap. Start with Phase 1 and work through incrementally. Each test added improves the library's reliability and makes future contributions safer.*
