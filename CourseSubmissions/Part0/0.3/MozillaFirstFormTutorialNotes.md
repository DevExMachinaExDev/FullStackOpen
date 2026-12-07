# Mozilla your first form article notes 

## What are web forms
- Forms are interaction on site, enter data which mostly goes to the server or stays on the client side to update interface.
- Made up of form controls. Things such as: multi line text fields, dropdown boxes, buttons, checkboxes or radio buttons.
- can be programmed to enforce formats or values and can be paired with text labels for visually impaired users.

## Designing your form
- Worth looking at UX principles
- Have a design for the webpage in mind before starting.
- You can do this on paper or using a web designing tool.

## Implementing our form HTML
- <form action="/my-handling-form-page" method="post">…</form> Defines a form, like a section or footer
- Action attribute defines the url where the forms collected data is sent when submitted.
- method = The HTTP method to send data (usually get or post).

## The <label>, <input>, and <textarea> elements
- <label for="name">Name:</label> how you associate label with below form element allowing different controls to select it, 
- <input type="text" id="name" name="user_name" /> an input type of a text box given an ide and a name
- type="email" allows insurance that the inputted text has an email format.
- void elements do not need closing tag e.g. <input> does not need </input>
- Text boxes default text goes in the value property but for a textArea it goes in between the html tags.

## The <button> element
- allows to submit data when the form is done.
- <p class="button">
  <button type="submit">Send your message</button>
</p> 
- type attribute of button is either submit(sends data to defined webpage), reset(all forms widgets = default value DON'T USE!), button (does nothing without additional JS)

## Basic form styling
- Use a CSS file and a link to style it just like any other HTML

## Sending form data to your web server
- form <action> attrivue defines where to send form data.
- data is sent as name-value pairs therefore the names are important when sending (think JSON).
- The server side will be sent each form element with its name and value and each server side language has its own way of dealing with this.
