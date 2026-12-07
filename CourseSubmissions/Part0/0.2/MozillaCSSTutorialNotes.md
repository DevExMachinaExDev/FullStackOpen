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

## Improving the text
- There are a few web safe fonts that are available on most computer systems but outside of that you will have to either include them in the site files or reference them from a third part e.g. https://fonts.google.com/
- html 
{
  font-size: 10px; 
  font-family: "Michroma", sans-serif;
}

/* FONTS - code copied from 3rd party websites to use for fonts. */
.michroma-regular 
{
  font-family: "Michroma", sans-serif;
  font-weight: 400;
  font-style: normal;
} Above code allows you to set all the HTML to the same font. using font family and setting the font lower.
- text-align allows aligning text to the centre
- letter-spacing allows you to adjust the spacing between letters.
- line-height allows you to multiply the height of text by the given value.

## CSS is all about boxes
- html elements are boxes that sit on top of or inside eachother referred to as the box model.
- padding = space around content.
- border = line around padding
- margin = space outside the border
- width = width of box.
- background-color: color behind content and padding
- color = color of the content 
- text-shadow = drop shadow on text
- display = the display mode.

## changing the page colour
- html{} selects entire document
- background-color: #00539f; sets the background colour to the hex value

## Styling the body
- width: 600px; forces the body width to be that many pixels wide
- margin: 0 auto; no margin. auto keyword does it to both left and right
- background-color: #ff9500; background colour change for just this element.
- padding: 0 20px 20px 20px; space around the content each value is a different side.
- border: 5px solid black; width and colour of the border all around the body.
- Some properties have shorthand versions e.g padding is shorthand for: padding-top: 0;
padding-right: 20px;
padding-bottom: 20px;
padding-left: 20px;

## Positioning and styling the main page title
- margin: 0; sets default h1 margins to 0 as default usually has a gap
- text-shadow: 3px 3px 1px black; drop shadow for text and its offset and size and color.

## Centering the image
- display: block; changes it from being inline display type which does not take margin values
- margin: 0 auto; now that it is a block display type this margin will work as expected
- max-width: 100%; this means the picture will only stretch to the size of its pixels and no further
- Text boxes default text goes in the value property but for a textArea it goes in between the html tags.

