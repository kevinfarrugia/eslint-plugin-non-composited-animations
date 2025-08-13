# eslint-plugin-non-composited-animations

An ESLint plugin for enforcing best practices in CSS by preventing [non-composited animations](https://developer.chrome.com/docs/lighthouse/performance/non-composited-animations).

## Requirements

- ESLint 8.57.0 or higher
- Node.js 18.18.0 or higher
- ESM (ECMAScript Modules) only
- Flat config system using either:
  - `eslint.config.mjs` (recommended, always works with ESM plugins)
  - `eslint.config.js` (only if your package.json has `"type": "module"`)

## Installation

```bash
# Using npm
npm install --save-dev eslint-plugin-non-composited-animations

# Using yarn
yarn add --dev eslint-plugin-non-composited-animations

# Using pnpm
pnpm add -D eslint-plugin-non-composited-animations

# For ESLint 8.57.0 with flat config, you'll also need:
npm install --save-dev @eslint/eslintrc @eslint/js
yarn add --dev @eslint/eslintrc @eslint/js
pnpm add -D @eslint/eslintrc @eslint/js
```

## Usage

**Note: This plugin is ESM-only.** It must be used with ESM configurations and can't be used with CommonJS `require()`.

### Configuration Options

There are two main ways to configure this plugin in your ESLint flat config:

### Option 1: Using extends (recommended, available from v1.10.0)

The simplest way to apply the recommended ruleset:

```css
import { defineConfig } from 'eslint/config';
import nonCompositedAnimations from 'eslint-plugin-non-composited-animations';

export default defineConfig([
  {
    files: ['**/*.css.ts'],
    ignores: ['src/**/theme-contract.css.ts'],
    extends: [nonCompositedAnimations.configs.recommended],
  },
];
```

### Option 2: Using plugins with explicit rule configuration

This approach gives you more control over individual rules:

```css
import { defineConfig } from 'eslint/config';
import nonCompositedAnimations from 'eslint-plugin-non-composited-animations';

export default defineConfig([
  {
    files: ['**/*.css.ts'],
    ignores: ['src/**/theme-contract.css.ts'],
    plugins: {
      'non-composited-animations': nonCompositedAnimations,
    },
    rules: {
      // Apply all recommended rules
      ...nonCompositedAnimations.configs.recommended.rules,

      // Optionally override specific rules
      // 'non-composited-animations/transition': 'warn', // Change severity from error to warn
    },
  },
];
```

### Recommended Configuration

The recommended configuration enables the following rules with error severity:

- `non-composited-animations/transition`: Prevents non-composited animations on `transition` property.
- `non-composited-animations/keyframes`: Prevents non-composited animations on `keyframes`.

## Rules

### non-composited-animations/transition

This rule enforces that the `transition` property is not used to animate properties that can cause non-composited animations. 

```css
// ❌ Incorrect
.my-property {
  transition: height 0.5s ease-in-out; /* Non-composited animation */
}

// ✅ Correct
.my-property {
  transition: transform 0.5s ease-in-out; /* Composited animation */
}
```

### non-composited-animations/keyframes

This rule prevents the use of `@keyframes` animations that can cause non-composited animations. It ensures that only composited properties are animated.

```css
// ❌ Incorrect
@keyframes myAnimation {
  from {
    height: 0; /* Non-composited animation */
  }
  to {
    height: 100px; /* Non-composited animation */
  }
}

// ✅ Correct
@keyframes myAnimation {
  from {
    opacity: 0; /* Composited animation */
  }
  to {
    opacity: 1; /* Composited animation */
  }
}
```

## Contributing

Contributors are welcome.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
