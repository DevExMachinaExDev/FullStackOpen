# General notes

## HTTP GET  
- HTTP protocol how server and web browser communicate
- The browser sends things like GET requests to the server and the server responds by sending back the requested item.
- Tagged items such as that tagged by img (and image) in html send of their own GET request to the server.

## Traditional web applications  
- HTML code can be formed from a traditional text being sent or it can be formed dynamically by passing in an object.
- Saving as template strings allows for variables to be changed within it.
- Old browsers are dumb in traditional web apps they just fetch HTML data from the server and all app logic is on the server.

## Running application logic in the browser
- In the network tab of the developer console window you can see that different types of requests.
- There are different requests such as for images, javascript code, css, html etc.
- xhttp.open('GET', '/data.json', true)
xhttp.send() These two lines do a HTTP GET request to the servers /data.json file.
- Javascript code here downloads the JSON data and forms a bullet point list from the note contents
- const data = JSON.parse(this.responseText)
console.log(data)

var ul = document.createElement('ul')
ul.setAttribute('class', 'notes')

data.forEach(function(note) {
  var li = document.createElement('li')

  ul.appendChild(li)
  li.appendChild(document.createTextNode(note.content))
})

document.getElementById('notes').appendChild(ul)

This code parses the JSON into data and then sets the list to be its elements.
- ul tag is an unorderedlist
- li tag is a list item. Only the content not the time stamps is added here.
- The console.log is displayed in the console window of the developer tools.
- code for opening the data comes before the send.... why? Its because this linexhttp.onreadystatechange = function() {
  if (this.readyState == 4 && this.status == 200)
Checks for current events being done and is only started when the readystate is at the 4 position, so this happen on any state change but is blocked by the if statement when not appropriate to call the rest.
- Event handler functions are called callback functions. This allows the browser to invoke the function at an appropriate time when events have occurred.

## Document Object Model or DOM
- HTML structures are tree structures, seen in elements tab and seen generally by the indentation of HTML code.
- DOM is an API enabling modification of element trees.
- previously in the above code we added to the ul branch  by adding li elements to it where the li is a smaller branch of the ul branch.

## manipulating the document object from the console
- Type document into console to access the html
- you can create variables with a name and then methods that get them e.g. list = document.getElementsByTagName('ul')[0] is taking the first element in an element with the tag name ul which happens to be the only one in the example is 'notes'
- foo = document.createElement('li') creates a list element.
- foo.textContent = 'new text'
- list.appendChild(foo) adds it to a list.
- Even though it updates on browser refreshing will remove as its not been pushed to the server.

## CSS
- Cascading style sheets language determines page appearance
- . is class selector
- . is followed by name of the class
- classes are attributes which can be added to html elements
- HTML decides the classes as such <div class = "notes"> The code here means the div hnow has the class notes which css refers to.
- .container {
  padding: 10px;
  border: 1px solid;
} A class with container here are outlined with a 1 pixel wide border and 10 pixel padding leaving 10px of empty space.
- classes are not the only attributes a html element can have, id can help javascript find that element for example.
- Elements tab of the dev tools allows you to see the styles.
- if you change elements in the console they will not be permanent unless pushed to the server.

## Loading a page containing javascript
- the below happen in order
- Browser fetches HTML this shows the page structure from the server using HTTP GET.
- HTML code links cause CSS to be fetcheed with CSS GET
- Javascript is also fetched.
- Browser executes Javascript code. This code contains a HTTP GET returning the notes as JSON data.
- When the data has been fetched the conditions of the Javascrip method are fulfilled and an even handler renders the notes onto the page.

## Forms and HTTP Post
- Form elements are a way of users interacting with a website they are made up of form controls/widgets which are things like radial buttons and text boxes etc.
- in our example the button on the form causes it to update.
- HTTP code 302 = URL redirect
- Network tab -> select request in list -> Payload tells you what was submitted in the form.
- <form action="/new_Note" method="POST"> define submitting the form is done as a HTTP POST request.
- app.post('/new_note', (req, res) => {
  notes.push({
    content: req.body.note,
    date: new Date(),
  })

  return res.redirect('/notes')
})

this code on the server is responsible for the post request it is creating the content and returning it.
- Server does not save to a database therefore notes disappear when the server resets

## AJAX
- Outdated from the early 2000s
- AJAX = Asynchronous Javascript and XML
- allows data to be fetched with Javascript without needing to rerender the page.
- URLS as used in this AJAX example about are unnaceptable as they dont use RESTful API's

## Single page app
- Pages that are a single page app use the SPA style (single page app)
- they don't fetch all the pages seperately but comprise only one HTML page fetched from the server with contents manipulated with JS (Javascript) executed by the browser.
- The form has no Action or method attributes to define where to send the input data when pressing send only one request is sent to the server
- POST request sends the new note already as JSON Data.
- The content-type is  application.json
- The server responds with a 201 created as there are no redirects used the browser stays on the same page.
- The Javascript handles the behaviour in browser.
- var form = document.getElementById('notes_form')
form.onsubmit = function(e) {
  e.preventDefault()

  var note = {
    content: e.target.elements[0].value,
    date: new Date(),
  }

  notes.push(note)
  e.target.elements[0].value = ''
  redrawNotes()
  sendToServer(note)
}
document.getElementById('notes_form') gets the HTML form element by that ID then subscribes to the onsubmit event.
- prevent default stops the default method from firing.
- The code then just pushes to the list and rerenders the list.
- var sendToServer = function(note) {
  var xhttpForPost = new XMLHttpRequest()
  // ...

  xhttpForPost.open('POST', '/new_note_spa', true)
  xhttpForPost.setRequestHeader('Content-type', 'application/json')
  xhttpForPost.send(JSON.stringify(note))
}
this code sents to the server.
- Sends with a HTTP post request, in hson format, with header content type as a Json string.


## Javascript libraries
- vanilla JS contains onle DOM API and JS
- JQuery is a library with easier to use tools than DOM
- It was supposed to be cross browser compatible however JS has advanced so much it is now likely not useful.
- SPA lend themselves to BackbonJS and AngularJS but their popularity has diminished.
- The current most popular is the React library.

## Full stack web development
- Two layers
- browser closer to the end-user and is top layer
- server is the bottom one there is often a database at the server layer also.
- Front end is JS and the browser Back end is the server.
- basically full stack means doing the lot!

## Javascript fatigue
- Javascript runs asyncronously, constantly changes and causes a lot of challenges.
- Javascript fatigue is fatigue from how quickly libraries tools and the language change.
