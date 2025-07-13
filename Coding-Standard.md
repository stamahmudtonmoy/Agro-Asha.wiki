# 1. HTML
* Use semantic tags: `<main>`, `<section>`, `<article>`, etc.
* Always begin with `<!DOCTYPE html>` and proper `<html>`, `<head>`, `<body>` structure.
* Use lowercase for element names and attributes.
* Use double quotes for attribute values.
* Indent nested elements by 2 spaces.

## References:
* [MDN HTML Guide](https://developer.mozilla.org/en-US/docs/Web/HTML)
* [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html#HTML_Style_Rules)
* [HTML Style Guide](https://www.w3schools.com/html/html5_syntax.asp)

# 2. CSS
* Use external stylesheets, avoid inline CSS.
* Follow BEM naming convention: `block__element--modifier`.
* Order CSS properties:
1. Positioning
1. Box model
1. Typography
1. Visual styles

## References:
* [SS: Cascading Style Sheets](https://developer.mozilla.org/en-US/docs/Web/CSS)
* [CSS Tutorial](https://www.w3schools.com/css/default.asp)
* [BEM-Introduction](https://getbem.com/introduction/)
* [CSS-Tricks](https://css-tricks.com/)

# 3. JavaScript
* Use ES6+ syntax (`let`, `const`, arrow functions, etc.).
* Use `camelCase` for variables/functions and `PascalCase` for classes.
* Avoid global variables—modularize code.
* Always use `===` for equality checks.
* Write comments for complex logic only.

## References:
* [JavaScript: Adding interactivity](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Adding_interactivity)
* [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript?tab=readme-ov-file#types)
* [ECMAScript 6](https://github.com/lukehoban/es6features?tab=readme-ov-file#arrows)
* [JavaScript Style Guide](https://www.w3schools.com/js/js_conventions.asp)

# 4. React.js (Frontend)
* One component per file, use PascalCase for components.
* Use hooks properly: `useState`, `useEffect`, etc.
* Lift state up and avoid prop drilling (use `Context` when needed).
* Naming: Components (`PascalCase`), variables/functions (`camelCase`).

## References:
* [Quick Start-React](https://react.dev/learn)

# 5. Node.js & Express.js (Backend)
* File/variable names: `camelCase`
* Model file names: `PascalCase` (e.g., `User.js`)
* Environment variables: `UPPER_SNAKE_CASE`
* Always use `try-catch` with `async/await`.
* Use `.env` for environment secrets.
* Sanitize user inputs to prevent injection attacks.

## References:
* [Best practices to consider when coding with Express.js](https://medium.com/@suresh02abi09/best-practices-to-consider-when-coding-with-express-js-99089e35e65a)
* [Fast, unopinionated, minimalist web framework for Node.js](https://expressjs.com/)
* [Node js Best Practices and Security](https://www.tatvasoft.com/blog/node-js-best-practices/)
* [Introduction to Node.js](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs)

# 6. MongoDB (Mongoose)
* Use `camelCase` for schema fields.
* Collection names: plural lowercase (`users`, `orders`)
* Model names: PascalCase (`User`, `Order`)
* Normalize data when needed; embed when performance benefits.

## References:
* [MongoDB Limits and Thresholds](https://www.mongodb.com/docs/manual/reference/limits/#naming-restrictions)
* [Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/)
* [Mongoose](https://mongoosejs.com/docs/guide.html)

# 7. Git & GitHub
* Use descriptive branch names:
1. `feature/login-form`
1. `bugfix/cart-crash`
1. `hotfix/deploy-issue`
* Write clear and concise commit messages.

## Reference:
* [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/)

# 8. Documentation & Comments
* Only add comments to explain why, not what.
* Use JSDoc for complex functions:
```
/**
 * Calculates total cost including tax.
 * @param {number} price
 * @param {number} taxRate
 * @returns {number}
 */
```

* Use Markdown for project documentation.

## Reference:
* [Basic Syntax The Markdown elements outlined in the original design document.](https://www.markdownguide.org/basic-syntax/)