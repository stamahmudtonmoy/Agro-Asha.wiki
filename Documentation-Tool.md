# Tool Used
We used JSDoc to automatically generate HTML documentation from JavaScript code comments.

#  Why JSDoc?
* Supports inline documentation using standard comment blocks
* Generates clean, navigable HTML documentation
* Widely used and actively maintained
* Easy to integrate with existing JS projects
* No manual HTML writing needed

# JSDoc Documentation

## Introduction
What is JSDoc?
JSDoc is a documentation generation tool for JavaScript code. It allows developers to write structured comments in their source code, which can be used to automatically generate HTML documentation. This helps improve code readability and maintainability by providing clear descriptions of functions, parameters, return types, and more.

## Basic Syntax
JSDoc uses comment blocks that start with `/**` and include annotations known as tags.

Example:
```
/**
 * Adds two numbers.
 * @param {number} a First number
 * @param {number} b Second number
 * @returns {number} The sum of a and b
 */
function add(a, b) {
  return a + b;
}
```

## Common Tags and Types
|Tag	        |                                      Purpose|
|---------------|---------------------------------------------|
|@param	        |               Documents a function parameter|
|@returns       |     Describes the return value of a function|
|@type	        |             Specifies the type of a variable|
|@description	|  Provides a detailed description of the code|
|@example	|                      Provides usage examples|
|@see	        |  References other documentation or resources|

## Installation
### Global Installation
```
npm install -g jsdoc
```
### Local Project Installation
```
npm install --save-dev jsdoc
```
## Usage
Follow the steps shown in the YouTube Video given below to have an idea about how to generate documentation from JS source codes using the “JSDoc” documentation tool -
Link: [Using JSDoc](https://youtu.be/Nqv6UkTROak?si=Yz9Z6pPMF_YQCAmR)
### Document Your Code
To document your code, start a comment with `/**` above the function, class, or module in your `.js` files.

#### Minimal:
```
/** Adds two numbers. */
function add(a, b) {
  return a + b;
}
```
#### Full Example with Tags:
```
/**
 * Adds two numbers and returns the result.
 * @param {number} a - First number
 * @param {number} b - Second number
 * @returns {number} Sum of a and b
 */
function add(a, b) {
  return a + b;
}
```
The more detail you include, the more helpful your documentation becomes.

## Exporting Documentation
To generate the documentation as HTML:

### For a Single File
```
jsdoc filename.js
```
### For a Folder
```
jsdoc ./src
```
### Using a Config File (optional)
`jsdoc.json` example:
```
{
  "source": {
    "include": ["./src"]
  },
  "opts": {
    "destination": "./docs",
    "recurse": true
  }
}
```
Then run:
```
jsdoc -c jsdoc.json
```

## Hosting
You can host the generated docs using GitHub Pages by placing them inside a /docs folder.

## Source Code Documentation Example:
### Source Code:
<img width="1891" height="537" alt="Source Code" src="https://github.com/user-attachments/assets/381e2c88-9f19-44f4-8151-ac6aab5de4a4" />

### HTML Documentation:
<img width="1883" height="1015" alt="Documentation" src="https://github.com/user-attachments/assets/0a32de3a-4539-4189-b0d2-fc481eac7f91" />

## Advantages and Disadvantages
### Advantages
1. Self-Documentation
* What it is: Embeds documentation within the code.
* Why it matters: Improves readability and helps developers understand functionality without referring to external docs.
2. Automated Documentation Generation
* What it is: Automatically creates HTML docs from comments.
* Why it matters: Saves time and reduces inconsistency between code and documentation.
3. IDE Integration
* What it is: Works with editors like VS Code to show tooltips and autocompletion.
* Why it matters: Improves the developer experience and coding speed.
4. Type Checking and IntelliSense
* What it is: Allows specifying types using `@type`, `@param`, etc.
* Why it matters: Enables better autocompletion and early error detection.

### Disadvantages
1. Overhead in Code Maintenance
* Issue: Requires extra effort to write and update comments.
* Consideration: Balance thoroughness with practicality to avoid burnout.
2. Potential for Outdated Documentation
* Issue: Comments can become outdated if not maintained.
* Consideration: Include doc checks during code reviews.
3. Learning Curve for New Developers
* Issue: New developers may struggle with JSDoc syntax.
* Consideration: Provide a style guide or onboarding resources.
4. Potential for Redundancy
* Issue: Some information may already be evident from code.
* Consideration: Avoid over-commenting; document only where clarity is needed.

## Conclusion
JSDoc is a powerful tool that enhances code documentation by turning annotated comments into structured, navigable HTML docs. With IDE support, type safety features, and automation, it fits well into modern JavaScript development. However, consistent use and maintenance are key to leveraging its full benefits without creating unnecessary overhead.
