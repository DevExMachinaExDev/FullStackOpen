# Mozilla CSS Tutorial notes

## What is CSS
- not a coding language, it is a style language for styling HTML elements
- Used to select particular elements of the HTML document and add things like margins, text size, fonts, colour etc.

## Applying CSS to your HTML
- <link href="styles/style.css" rel="stylesheet" /> in the html is used to reference a style sheet in the head.

## CSS syntax basics
- p {
  color: red;
  width: 500px;
  border: 1px solid black;
}
- In above example p is the selector it selects all paragraphs
- between braces sets all the properties within e.g. the color width and the thickness and color of the border.
- each variable and its value is a declaration.
- a colon seperates the property and its value and a semi colon separates declarations from one another.
- using commas you can use multiple selectors e.g. works on 
-p,
.my-class,
#my-id {
  color: red;
}
- Element Selector: Selects elements with a particular HTML tag e.g. p or h1
- Class Selector: Selects elements with a specific class using . e.g. .button.
- ID Selector: Selects a unique element using its ID using # e.g. #unique-id.
- Universal Selector: Selects all elements using *.
