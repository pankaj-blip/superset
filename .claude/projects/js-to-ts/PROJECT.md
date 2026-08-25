# JavaScript to TypeScript Migration Project

Historical record of the progressive migration of the Apache Superset frontend
from JavaScript to TypeScript. The migration is effectively complete: no `.js`
or `.jsx` application source remains under `superset-frontend/src`,
`superset-frontend/packages` or `superset-frontend/plugins`.

## 📁 Project Documentation

- **[AGENT.md](./AGENT.md)** - Technical migration guide for agents (type reference, patterns, validation)
- **[COORDINATOR.md](./COORDINATOR.md)** - Strategic workflow for coordinators (file selection, task management, integration)

Both documents were written while the migration was in progress and name files
that have since been converted or removed. Treat them as reference material for
the conversion technique, not as an inventory of work left to do.

**Command:** `/js-to-ts <filename>` - See [../../commands/js-to-ts.md](../../commands/js-to-ts.md)

## 📊 Migration Status

Measured with:

```bash
find superset-frontend/src superset-frontend/packages superset-frontend/plugins \
  -name node_modules -prune -o \( -name '*.js' -o -name '*.jsx' \) -print
```

Result: 6 `.js` files, 0 `.jsx` files. None of them are application source:

- `packages/superset-ui-core/__mocks__/mockExportString.js`
- `packages/superset-ui-core/__mocks__/mockExportObject.js`
- `packages/generator-superset/jest.config.js`
- `packages/generator-superset/generators/app/index.js`
- `packages/generator-superset/generators/plugin-chart/index.js`
- `packages/generator-superset/generators/plugin-chart/templates/test/__mocks__/mockExportString.js`

The two Jest mocks intentionally stay JavaScript, and `generator-superset` is a
Yeoman generator that runs on Node rather than being bundled into the app. There
is no committed plan to convert them; doing so would be an aspiration, not
scheduled work.

Because the counts above are measured rather than tracked, re-run the command
instead of trusting any number written down here.

## 📈 Migration Standards

Any remaining or future conversion is expected to keep the gates the original
migration used:

- `npm run type` passes after each file
- No `any` types introduced
- All imports properly typed
- ESLint validation passes
- Test coverage preserved, and added where a converted file had none

---

*This is a claudette-managed refactor. Documentation and coordination resources
are organized under `.claude/projects/js-to-ts/`.*
