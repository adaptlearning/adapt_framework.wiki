Adapt Framework v5.12.0 introduced a significant architectural change, replacing the RequireJS (AMD) module system with Rollup and adding support for ES6 modules and React/JSX templates.

**Key Changes:**

- **Module System**: Migrated from RequireJS (AMD) to Rollup bundler with ES6 `import`/`export` syntax
- **Template Support**: Added React and JSX template support alongside existing Handlebars templates
- **Developer Experience**: Modern JavaScript tooling with improved build performance

See the pull requests and reference links below for technical details and further reading.

### Pull requests

- [issue/2824 Replaced requirejs with rollup for module bundler](https://github.com/adaptlearning/adapt_framework/pull/2827)
- [issue/2824-jsx Added React support to issue/2824](https://github.com/adaptlearning/adapt_framework/pull/2829)
- [issue/2824-jsx React version of accordion](https://github.com/adaptlearning/adapt-contrib-accordion/pull/97)

### References

#### JSX

**Note:** Adapt Framework currently uses React 17. These links reference React 18+ documentation, but JSX syntax concepts remain the same across versions.

- [Writing Markup with JSX](https://react.dev/learn/writing-markup-with-jsx)
- [Describing the UI](https://react.dev/learn/describing-the-ui)
- [JavaScript in JSX with Curly Braces](https://react.dev/learn/javascript-in-jsx-with-curly-braces)

**Additional Resources:**

- [What is JSX](https://www.reactenlightenment.com/react-jsx/5.1.html)
- [Declarative vs imperative](https://codeburst.io/declarative-vs-imperative-programming-a8a7c93d9ad2)

#### ES6 Modules

- [Import directives](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)
- [Export directives](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)
