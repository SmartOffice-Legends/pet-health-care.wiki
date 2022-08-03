# This page is created for following configuration changes and giving a general overlook of Eslint configuration file eslintrc.json

* In this project Eslint is also used for code styling using airbnb style guide.

* Test linting is enabled for jasmine.

* Test linting is using es2021.

* Test linting is used for browsers.

* .eslintignore file can be used for making Eslint ignore files.

* .vscode/settings.json auto detects problems at each file save and corrects them if possible and validation is set for typescript.

`{ "editor.codeActionsOnSave": {
      "source.fixAll.eslint": true
    },
    "eslint.validate": ["typescript"]
}`

**Eslint [Usage and configuration](https://eslint.org/docs/latest/user-guide/getting-started) steps can be accessed from the link.**

**Eslint [cli options](https://eslint.org/docs/latest/user-guide/command-line-interface) can be accessed from the link.**

## Rules used at this project

1. "no-duplicate-imports": "error"

   **Disallow duplicate module imports**
1. "no-unused-private-class-members": "error"

   **Disallow unused private class members**
1. "no-use-before-define": "error"

   **Disallow the use of variables before they are defined**
1. "require-atomic-updates": "error"

   **Disallow assignments that can lead to race conditions due to usage of await or yield**
1. "arrow-body-style": ["error", "always"]

   **Require braces around arrow function bodies**
1. "camelcase": ["error", {"properties": "always"}]

   **Enforce camelcase naming convention**
1. "capitalized-comments": ["error", "always"]

   **Enforce or disallow capitalization of the first letter of a comment**
1. "complexity": "error"

   **Enforce a maximum cyclomatic complexity allowed in a program**
1. "eqeqeq": "error"

   **Require the use of === and !==**
1. "prefer-const": "error"

   **Require const declarations for variables that are never reassigned after declared**
1. "require-await": "error"

   **Disallow async functions which have no await expression**
1. "spaced-comment": ["error", "always"]

   **Enforce consistent spacing after the "//" or "/*" in a comment**
1. "arrow-parens": ["error", "always"]

   **Require parentheses around arrow function arguments**
1. "max-len": ["error", { "code": 180 }]

   **Enforce a maximum line length**
1. "import/prefer-default-export": "off"

   **When there is only a single export from a module, prefer using default export over named export.**
1. "no-console": "off"

   **Disallow the use of console**


