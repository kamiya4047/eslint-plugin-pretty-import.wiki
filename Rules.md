## `separate-type-imports`

Enforces the use of separate `import type` declarations instead of inline type
imports for improved code clarity and build optimization.

### Rule Details

This rule enforces consistent usage of TypeScript's `import type` syntax for
importing types, preventing the mixing of type and value imports within the same
statement. It automatically converts inline type imports to separate
declarations.

The rule provides automatic fixes by:

1. Converting inline type imports to separate `import type` statements
2. Splitting mixed import statements into distinct type and value imports
3. Preserving import aliases and maintaining proper syntax

### Examples

#### ❌ Incorrect

```typescript
// Inline type imports mixed with values
import { useState, type ComponentProps, useEffect } from 'react';

// Type-only imports using regular import syntax
import { type User, type Profile } from './types';

// Mixed default and inline type imports
import React, { type FC, useState } from 'react';

// Type import with alias mixed with values
import { type User as UserType, getName } from './utils';
```

#### ✅ Correct

```typescript
// Separate type and value imports
import { useState, useEffect } from 'react';
import type { ComponentProps } from 'react';

// Pure type imports using import type
import type { User, Profile } from './types';

// Separate default, value, and type imports
import React, { useState } from 'react';
import type { FC } from 'react';

// Separate type import with alias
import { getName } from './utils';
import type { User as UserType } from './utils';
```

### Benefits and Rationale

#### Code Clarity

- **Explicit Intent**: Clearly distinguishes between runtime dependencies and
  compile-time type dependencies
- **Easier Maintenance**: Developers can immediately identify which imports are
  used only for typing
- **Consistent Patterns**: Establishes uniform import conventions across the
  codebase

#### Build Optimization

- **Bundle Size**: Bundlers can more effectively eliminate type-only imports
  during tree-shaking
- **Compilation Speed**: TypeScript compiler can optimize type-only imports for
  faster builds
- **Type Erasure**: Makes TypeScript's type erasure process more explicit and
  predictable

#### Development Experience

- **IDE Support**: Better IntelliSense and refactoring support when types are
  clearly separated
- **Dependency Analysis**: Tools can more accurately analyze runtime vs.
  compile-time dependencies
- **Code Reviews**: Easier to review changes that affect only types vs. runtime
  behavior

### Automatic Fixing

This rule provides comprehensive automatic fixing:

#### Converting Inline Type Imports

```typescript
// Before
import { useState, type FC } from 'react';

// After
import { useState } from 'react';
import type { FC } from 'react';
```

#### Splitting Mixed Imports

```typescript
// Before
import React, { useState, type ComponentProps } from 'react';

// After
import React, { useState } from 'react';
import type { ComponentProps } from 'react';
```

#### Preserving Aliases

```typescript
// Before
import { getValue, type User as UserType } from './utils';

// After
import { getValue } from './utils';
import type { User as UserType } from './utils';
```

#### Handling Multiple Types

```typescript
// Before
import { api, type User, type Profile, helper } from './services';

// After
import { api, helper } from './services';
import type { User, Profile } from './services';
```

### Edge Cases and Special Scenarios

### Default Type Imports

```typescript
// Already correct - default type import
import type React from 'react';

// Will be flagged and fixed
import { type default as React } from 'react';
// Fixed to:
import type { default as React } from 'react';
```

#### Namespace Imports

```typescript
// Type-only namespace imports remain unchanged
import type * as Types from './types';

// Mixed namespace imports (rare but handled)
import * as Utils, { type Config } from './utils';
// Would be appropriately split
```

#### Re-export Statements

This rule does not modify re-export statements:

```typescript
// These remain unchanged
export { type User } from './types';
export type { User } from './types';
```

#### Dynamic Imports

Dynamic imports are not affected by this rule:

```typescript
// These remain unchanged
const module = await import('./module');
const types = await import('./types');
```

### When Not to Use This Rule

Consider disabling this rule if:

- **Legacy Compatibility**: Your project uses TypeScript versions older than 3.8
- **Team Preference**: Your team explicitly prefers inline type imports for
  brevity
- **Tool Constraints**: You're using tools that specifically require inline type
  imports
- **Migration Overhead**: The codebase is too large to migrate all at once

### TypeScript Configuration

#### Compatibility Requirements

- **TypeScript**: Version 3.8 or higher (for `import type` syntax support)
- **Parser**: Requires `@typescript-eslint/parser` for TypeScript parsing

#### ESLint Configuration

To use this rule, you must configure ESLint to use the TypeScript parser. For
more information about setting up typed linting, see the [TypeScript ESLint
documentation](https://typescript-eslint.io/getting-started/typed-linting).

```javascript
// eslint.config.js
import prettyImport from '@kamiya4047/eslint-plugin-pretty-import';
import tsParser from '@typescript-eslint/parser';

export default [
  {
    files: ['**/*.ts', '**/*.tsx'],
    languageOptions: {
      parser: tsParser,
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
    plugins: {
      'pretty-import': prettyImport
    },
    rules: {
      'pretty-import/separate-type-imports': 'error'
    }
  }
];
```

For legacy `.eslintrc` configuration:

```json
{
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaVersion": 2020,
    "sourceType": "module",
    "project": "./tsconfig.json"
  },
  "plugins": ["@kamiya4047/pretty-import"],
  "rules": {
    "pretty-import/separate-type-imports": "error"
  }
}
```

#### TypeScript Compiler Options

For optimal results, consider these TypeScript compiler options:

```json
{
  "compilerOptions": {
    "importsNotUsedAsValues": "error",
    "preserveValueImports": true,
    "isolatedModules": true
  }
}
```

These options work synergistically with this ESLint rule to ensure proper type
import handling.

---

## `sort-import-groups`

Groups and sorts imports with CSS grouping at the bottom.

### Rule Details

This rule enforces a specific 6-group hierarchy for organizing imports:

1. **Built-ins** - `node:fs`, `bun:sqlite`, etc.
2. **External** - npm packages
3. **Local Patterns** - `@/utils`, `~/lib` (configured aliases)
4. **Local** - `./utils`, `../components`
5. **Namespace** - `import * as`
6. **Types** - `import type`

Additionally, it groups CSS imports (`.css`, `.scss`, `.sass`, `.less`) and
places them at the bottom, as CSS doesn't affect JavaScript code logic.

JavaScript side effects (`import 'polyfill'`) act as "rivers" that maintain
their original positions and separate import sections.

### Options

```typescript
{
  // Path aliases (default: [])
  localPatterns: string[];
  
  // Group CSS at bottom (default: true)
  groupStyleImports: boolean;
  
  // Built-in prefixes (default: ['node:', 'bun:'])
  builtinModulePrefixes: string[];
}
```

#### Blank Line Rules

- Groups are separated by exactly one blank line
- No blank lines within groups  
- These rules are enforced automatically

### Examples

#### ❌ Incorrect

```typescript
import { z } from 'zod';
import { ReadStream } from 'node:fs';
import './styles.css';
import assert from 'node:assert';
import { useState } from 'react';
import Button from './components/button';
```

#### ✅ Correct

```typescript
import { ReadStream } from 'node:fs';
import assert from 'node:assert';

import { useState } from 'react'; 
import { z } from 'zod';

import Button from './components/button';

import './styles.css';
```

#### With JavaScript Side Effects (Rivers)

```typescript
// Original
import { utils } from '@/utils';
import './reset.css';
import 'polyfill';  // JavaScript side effect
import './theme.css';
import { Component } from './component';

// After sorting
import { utils } from '@/utils';

import 'polyfill';  // JavaScript river stays in position

import { Component } from './component';

import './reset.css';  // CSS moved to bottom
import './theme.css';
```

#### With Local Patterns

```json
{
  "pretty-import/sort-import-groups": ["error", {
    "localPatterns": ["@/", "~/", "#/"]
  }]
}
```

```typescript
import * as fs from 'node:fs';

import { useState } from 'react';
import axios from 'axios';

import { formatDate } from '@/utils/date';  // Local pattern
import { helpers } from '~/lib/helpers';    // Local pattern  

import Button from './components/button';   // Local relative

import type { User } from './types';        // Type import

import './styles.css';                      // CSS at bottom
```

### Integration with Other Rules

This rule is designed to work with:

- `separate-type-imports` - Runs first to convert inline type imports
- `sort-import-names` - Sorts named imports within each import statement

Use all three rules together for complete import organization:

```js
import prettyImport from '@kamiya4047/eslint-plugin-pretty-import';

export default [
  {
    plugins: { 'pretty-import': prettyImport },
    rules: {
      // Runs first
      'pretty-import/separate-type-imports': 'error',

      // Then groups
      'pretty-import/sort-import-groups': 'error',

      // Finally sorts names
      'pretty-import/sort-import-names': 'error'
    }
  }
];
```

### When Not to Use

- If your project depends on CSS load order
- If you prefer different import grouping conventions
- If you want to keep CSS imports in their original positions

---

## `sort-import-names`

Sorts named imports within import statements alphabetically.

### Rule Details

This rule enforces alphabetical sorting of named imports within each import
statement, with support for case-insensitive sorting.

The rule uses the same character priority system as the main sorting algorithm:

1. Special characters (`$`, `_`, etc.)
2. UPPERCASE letters  
3. lowercase letters

### Options

```typescript
{
  // Case insensitive sorting (default: false)
  caseInsensitive: boolean;
}
```

### Examples

#### ❌ Incorrect

```typescript
import { useState, useEffect, useMemo } from 'react';
import { ZodError, z, ZodSchema } from 'zod';
```

#### ✅ Correct

```typescript
import { useEffect, useMemo, useState } from 'react';
import { z, ZodError, ZodSchema } from 'zod';
```

#### Case Sensitive Sorting (Default)

```typescript
// Before
import { zeta, Alpha, beta } from './constants';

// After  
import { Alpha, beta, zeta } from './constants';
```

#### Case Insensitive Sorting

```json
{
  "pretty-import/sort-import-names": ["error", { "caseInsensitive": true }]
}
```

```typescript
// Before
import { Zeta, alpha, Beta } from './constants';

// After
import { alpha, Beta, Zeta } from './constants';
```

#### Character Priority Examples

```typescript
// Special characters → UPPERCASE → lowercase
import { $store, AUTH_TOKEN, apiClient } from './constants';
import { _private, PUBLIC_API, utils } from './helpers';
```

#### Mixed Import Types

The rule handles different import specifier types correctly:

```typescript
// Default, namespace, and named imports
import defaultExport, * as namespace, { namedA, namedB } from './module';

// Only sorts the named imports part
import defaultExport, * as namespace, { namedA, namedB } from './module';
//                                     ^^^^^^^^^^^^^^^^^ sorted
```

#### With Aliases

```typescript
// Before
import { longFunctionName as short, anotherFunction as af, basicFunction } from './utils';

// After (sorted by imported name, not alias)
import { anotherFunction as af, basicFunction, longFunctionName as short } from './utils';
```

### Integration with Other Rules

This rule is designed to work seamlessly with:

- `separate-type-imports` - Processes inline type imports first
- `sort-import-groups` - Organizes imports into groups

The warn/error configurations use all three rules:

```js
export default [
  {
    plugins: { 'pretty-import': prettyImport },
    rules: {
      // 1. Convert inline types
      'pretty-import/separate-type-imports': 'error',

      // 2. Group imports  
      'pretty-import/sort-import-groups': 'error',

      // 3. Sort within imports
      'pretty-import/sort-import-names': 'error',
    }
  }
];
```

### Rule Behavior

#### Skips Single Imports

The rule only applies to import statements with multiple specifiers:

```typescript
// No changes - single import
import { useState } from 'react';

// Gets sorted - multiple imports  
import { useState, useEffect, useMemo } from 'react';
```

#### Skips Side Effect Imports

```typescript
// No changes - side effect import
import './styles.css';
import 'polyfill';
```

#### Skips Inline Type Imports

When used with `separate-type-imports`, this rule automatically skips imports
that contain inline type imports, allowing the type separation to happen first:

```typescript
// This will be processed by separate-type-imports first
import { useState, type ComponentProps } from 'react';

// After separate-type-imports runs, sort-import-names processes the result
import { useState } from 'react';
import type { ComponentProps } from 'react';
```

### When Not to Use

- If you prefer a different sorting order (e.g., by usage frequency)
- If you want to maintain manual import organization  
- If you're using other import sorting tools that conflict


