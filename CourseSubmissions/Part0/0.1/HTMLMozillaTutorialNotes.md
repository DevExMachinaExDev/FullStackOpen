# HTML Mozzila tutorial notes.

- Hyper text markup language
- Uses a series of elements to enclose text content in particular ways
- Note that text is between two element tags and the ending tag has a forward slash in it e.g. <p>This is a paragraph.</p>
- <p> paragraph
- <li> list elements as bullet points
- HTML also makes text and images link to other webpages and embeds videos images data tables etc.
- <!doctype html> Used to be a link to html rules now is necessary to make it work correctly.
- <html> wraps all the html code
- <head> contains everything about the page that is not the content itself e.g. keywords, page description etc.
- <meta charset="utf-8"> Sets the character set to UTF-8
- <meta name="viewport" content="width=device-width"> makes sure that the page only renders in the viewport especially relevant to prevent mobil devices not fitting the content.
- <title> title in browser tab and description when bookmarked.
- <body> contains the content to display on the web page.

## Embedding images
- <img src="" alt="My test image" /> How we display images. src is the location of the image file, alt text should be descriptive of image as displayed when not loading correctly or for disability purposes

## Marking up text
- <h1> to <h6> different heading sizes.

## Paragraphs
- used regularly for containing paragraphs of text
- <p>This is a paragraph.</p>

## Lists
- Are used for when there are lists of information.
- 2 main types, ordered lists where the order does matter and unordered lists where it doesn't.
- list items act as children of the  list.
- <ol> 
  <li> This is a list item.
  <li> This is also a list item.
</ol> Ordered list structure
- <ul> 
  <li> This is a list item.
  <li> This is also a list item.
</ul> UnOrdered list structure

## Links
- <a href="https://www.mozilla.org/en-US/about/manifesto/">
  Mozilla Manifesto </a>
- Mozilla manifesto above is the text the link shows and the href is the address.
- do not omit the https://
