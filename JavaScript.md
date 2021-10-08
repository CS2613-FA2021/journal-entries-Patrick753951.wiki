# JavaScript

# HTML <img src="https://upload.wikimedia.org/wikipedia/commons/6/61/HTML5_logo_and_wordmark.svg" width = "100" height = "100" alt="HTML5" align=center /> 

## Introduction
- What is HTML?
1. HTML is the standard markup language for Web pages.
2. We can use it to create a website
3. It is very easy to learn

## Basic information for HTML
- All HTML documents ***must*** start with a document type declaration `<!DOCTYPE html>`.
  - ***important*** notes for `<!DOCTYPE html>`:
  1. It ***must only appear once***, at the top of the page (before any HTML tags).
  2. This declaration represents the document type, and helps browsers to display web pages correctly.
  3. This declaration is not case sensitive.
  4. How to declaration for HTML5:
  ```html
  <!DOCTYPE html>
  ```
- The HTML document itself begins with `<html>` and ends with `</html>`.
- The visible part of the HTML document is between `<body>` and `</bod >`.
- Here is a sample example for HTML
```html
<!DOCTYPE html>
<html>
<head>
<title>Page Title</title>
</head>
<body>

<h1>My First Heading</h1>
<p>My first paragraph.</p>

</body>
</html>
```

- Meaning of tags in the example
1. `<!DOCTYPE html>`: Indicate that this document is HTML file
2. `<html>`: root element of an HTML page, and it defines the whole HTML document.
3. `<head>`: contains meta information about the HTML page
4. `<title>`: a title for the HTML page 
5. `<body>`: defines the document's body, and is a container for all the visible contents
6. `<h1>`: defines a large heading
7. `<p `: defines a paragraph

## Element
- An HTML element is defined by a start tag, some content, and an end tag:
- The HTML element is everything from the start tag to the end tag
- for example:
```html
<tagname> Content </tagname>
```

### important notes
- Nested
  - All HTML documents consist of nested HTML elements.
  - Here is an example
  ```html
  <!DOCTYPE html>
  <html>
  <body>

  <h1>My First Heading</h1>
  <p>My first paragraph.</p>

  </body>
  </html>
  ```
- ***Never Skip the End Tag***
  - Even if some HTML elements will display correctly, even if you ***forget the end tag*** like `<p>`
- Empty HTML Elements
  - HTML elements with ***no content*** are called empty elements like `<br>`
- HTML tags are not case sensitive

### Some tags:
1. `<h1>` to `<h6>`: Heading, h1 define the most important heading, h6 define the least important heading.
2. `<p>`: Paragraphs
3. `<a>`: Link
4. `<img>`: Images
5. `<br>`: new line

## Attributes
- ***All*** HTML elements can have attributes
- Attributes provide additional information about elements
- Attributes are always specified in the ***start tag***
- Attributes usually come in name/value pairs like: ***name="value"***

### href
- This attribute is in the `<a>` tag, The `href` attribute specifies the URL of the page the link goes to
```html
<a href="https://www.google.com">Google</a>
```

### src
- This attribute is in the `<img>` tag, The `src` attribute specifies the path to the image to be displayed
```html
<img src="img_dog.jpg">
```
- Here we have two typr of URL for `src` attribute
  - Absolute URL: It is a links to an external image that is hosted on ***another*** website
  ```html
  <img src="www.google.com/images/img_dog.jpg">
  ```
  - Relative URL: It is a links to an image that is hosted ***within the website***
  ```html
  <img src="img_dog.jpg">
  ```
  - ***Important Notes for Relative URL:***
  1. If the URL begins without a slash, it will be relative to the current page
  ```html
  <img src="img_dog.jpg">
  ```
  2. If the URL begins with a slash, it will be relative to the domain
  ```html
  <img src="/images/img_dog.jpg">
  ```

### width and height
- The `width` and `height` attributes are in `<img>` tag, which specifies the width and height of the image (***in pixels***)
```html
<img src="img_dog.jpg" width="500" height="600">
```

### alt 
- If the image for some reason cannot be displayed, The `alt` attribute for the `<img>` tag specifies an alternate text for an image
```html
<img src="img_does_not_exist.jpg" alt="Girl with a jacket">
```

### style 
- This attribute is used to add styles to an element, such as color, font, size, and more
```html
<p style="color:red;">This is a red paragraph.</p>
```

### lang 
- We should ***always*** include the `lang` attribute inside the `<html>` tag, to declare the language of the Web page
```html
<!DOCTYPE html>
<html lang="en">
<body>
...
</body>
</html>
```

- Country codes can also be added to the language code in the lang attribute
  - The first two characters define the language of the HTML page, and the last two characters define the country
```html
<!DOCTYPE html>
<html lang="en-US">
<body>
...
</body>
</html>
```

### title 
- The `title` attribute defines some extra information about an element
- The value of the title attribute will be displayed as a tooltip when you mouse over the element
```html
<p title="I'm a tooltip">This is a paragraph.</p>
```

### ***Suggestions***:
1. Always Use Lowercase Attributes
2. Always Quote Attribute Values
3. Double quotes around attribute values are the most common in HTML, but single quotes can also be used
4. In some situations, when the attribute value itself contains double quotes, it is necessary to use single quotes

## Advantage
- Every browser supports HTML Language
- Easy to learn and use
- HTML is easy enough to write
- HTML also allows the utilization of templates, which makes designing a webpage easy

## Disadvantage
- HTML only can create static and plain pages so if we’d like dynamic pages then HTML isn’t useful
- I need to write down tons of code for creating an easy webpage
- Alone HTML does not have many capabilities. Html alone can create basic web pages nothing much

## reference
- [W3school](https://www.w3schools.com/html/default.asp)
- [video tutorial about HTML5 and CSS3 at Youtube](https://www.youtube.com/watch?v=mU6anWqZJcc)

# Syntax and semantics

## Values, Types, and Operators

### reference

## Functions

### reference

## Objects, Arrays, and Classes

### reference

## Anonymous Functions

### reference

## Unit Testing with Jest

### reference

# Data Structures and Libraries

## Modules

### reference

## Asynchronous Programming

### reference

# Supported Paradigms

# Under the Hood

