# Configuration
Configuration file is a `JSON` file, by default `.mftrc.json` in the current directory. Path to configuration can be specified by optional command-line argument.

```
npx markdown-file-tree [configPath]
```

Configuration values are as follows:

- `exclude`
  - What paths shall be excluded (exclude is preferred to include). Array of JavaScript RegEx strings.
  - **Type:** Array of [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions)
  - **Default value:** `[ '\\.git', '_Sidebar', 'node_modules' ]`
- `include`
  - What paths shall be included (exclude is preferred to include). Array of JavaScript RegEx strings.
  - **Type:** Array of [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions)
  - **Default value:** `[ '.*\\.md$' ]`
- `maxDepth`
  - Maximum depth of recursion. Source root directory is 0.
  - **Type:** non-negative integer
  - **Default value:** `Number.MAX_SAFE_INTEGER`
- `rootFileName`
  - The root file name. Directory roots shall have the same name as the directory itself.
  - **Type:** string
  - **Default value:** `'Home.md'`
- `source`
  - Source root directory.
  - **Type:** string
  - **Default value:** `'.'`
- `output`
  - Output file.
  - **Type:** string
  - **Default value:** `'_Sidebar.md'`