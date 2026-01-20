# Scientific Calculator Implementation Plan

## Goal Description
Build a modern, scientifically capable calculator with a premium "Glassmorphism" UI. The app will be centered on the screen and built for performance using Vanilla JavaScript and Vite.

## Proposed Architecture
We will strictly separate logic from presentation.

### Structure
```text
/
├── index.html          # Entry point, contains the base HTML layout
├── package.json        # Dependencies (Vite)
└── src/
    ├── style.css       # CSS Variables, Glassmorphism effects, Grid layout
    ├── calculator.js   # Pure math logic (Calculator class)
    └── main.js         # Event listeners and DOM manipulation
```

## Proposed Changes

### 1. Project Initialization
#### [NEW] [package.json](file:///c:/Users/HP/OneDrive/Desktop/callc/package.json)
- Setup Vite for a fast development server.

### 2. UI Implementation
#### [NEW] [index.html](file:///c:/Users/HP/OneDrive/Desktop/callc/index.html)
- Main container div.
- Output display (previous operand, current operand).
- Grid layout for buttons.

#### [NEW] [src/style.css](file:///c:/Users/HP/OneDrive/Desktop/callc/src/style.css)
- **Theme**: Dark mode with vibrant accent colors.
- **Glassmorphism**: Use `backdrop-filter: blur()`, semi-transparent backgrounds, and subtle borders.
- **Layout**: `display: grid` for buttons, `flex` for centering the app on the screen.

### 3. Logic Implementation
#### [NEW] [src/calculator.js](file:///c:/Users/HP/OneDrive/Desktop/callc/src/calculator.js)
- **Class `Calculator`**:
    - `clear()`: Reset state.
    - `delete()`: Remove last character.
    - `appendNumber(number)`: Add digit to display.
    - `chooseOperation(operation)`: Set current operator.
    - `compute()`: Perform the math.
    - `scientific(func)`: Handle sin, cos, tan, log, etc.

#### [NEW] [src/main.js](file:///c:/Users/HP/OneDrive/Desktop/callc/src/main.js)
- Select all DOM elements.
- Instantiate `Calculator`.
- Add event listeners for clicks and key presses.

## Verification Plan
### Manual Verification
- **Visual**: Ensure the calculator is perfectly centered and the glass effect works.
- **Functional**:
    - Check strictly: `2 + 2 = 4`
    - Check floating point: `0.1 + 0.2` (handle precision)
    - Check scientific: `sin(90)` (ensure degree/radian handling is clear)
    - Check clear/delete functionality.
