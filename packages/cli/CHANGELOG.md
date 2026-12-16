# work-journal

## 2.1.2

### Patch Changes

- e193dff: Fix work-journal init not finding the bundled templates; build with tsc instead of tsup

## 2.1.1

### Patch Changes

- 060a8e7: Fill $month and $monthName in the monthly template; monthly entries no longer render with literal placeholders.

## 2.1.0

### Minor Changes

- 6bfdf25: Drop yargs and date-fns in favour of node:util parseArgs and built-in Date helpers; the CLI now has zero runtime dependencies. Adds -v/--version (now reporting the CLI's own version) and -h.

## 2.0.1

### Patch Changes

- Restore README in published npm package

## 2.0.0

### Major Changes

- Switch to ESM build, drop Node 18 support, update all dependencies to fix security vulnerabilities

## 1.0.5

### Patch Changes

- 0f2228d: Fix template path resolution broken in production builds

## 1.0.4

### Patch Changes

- 34d017d: Fix CI/CD pipeline by supplying the correct token

## 1.0.3

### Patch Changes

- 7182182: Fix template copying when running the init command from an npm installation

## 1.0.2

### Patch Changes

- acf1d9e: 📚 Enhancement of README documentation:

  - Moved project tagline to top for immediate clarity
  - Added badges for project status indicators
  - Added the missing `$month` placeholder token to reference table
  - Improved organization with section anchors and clearer structure
  - Added visual examples (VS Code task flow and journal example)
  - Updated repository diagram to include dist/ and changeset/ directories
  - Added note about corepack for Node 20+ users
  - Added CLI reference with --help output
  - Enhanced with configuration examples and template lookup visualization

## 1.0.1

### Patch Changes

- e7a17cc: Fixed a bug in release automation
- e7a17cc: Updated changeset ID format to be human-readable
