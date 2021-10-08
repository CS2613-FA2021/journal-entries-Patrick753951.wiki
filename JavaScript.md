# JavaScript

# HTML

## Introduction
- What is HTML?
1. HTML is the standard markup language for Web pages.
2. We can use it to create a website
3. It is very easy to learn

## Basic information for HTML
- All HTML documents ***must*** start with a document type declaration < !DOCTYPE html >.
  - ***important*** notes for < !DOCTYPE html >:
  1. It ***must only appear once***, at the top of the page (before any HTML tags).
  2. This declaration represents the document type, and helps browsers to display web pages correctly.
  3. This declaration is not case sensitive.
  4. How to declaration for HTML5:
  ```
  <!DOCTYPE html>
  ```
- The HTML document itself begins with < html > and ends with < /html >.
- The visible part of the HTML document is between < body > and < /body >.
- Here is a sample example for HTML
```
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
1. < !DOCTYPE html >: Indicate that this document is HTML file
2. < html >: root element of an HTML page, and it defines the whole HTML document.
3. < head >: contains meta information about the HTML page
4. < title >: a title for the HTML page 
5. < body >: defines the document's body, and is a container for all the visible contents
6. < h1 >: defines a large heading
7. < p >: defines a paragraph

## Element
- An HTML element is defined by a start tag, some content, and an end tag:
- The HTML element is everything from the start tag to the end tag
- for example:
```
<tagname> Content </tagname>
```

### important notes
- Nested
  - All HTML documents consist of nested HTML elements.
  - Here is an example
  ```
  <!DOCTYPE html>
  <html>
  <body>

  <h1>My First Heading</h1>
  <p>My first paragraph.</p>

  </body>
  </html>
  ```
  - Some HTML elements will display correctly, even if you ***forget the end tag*** like < p >
  - HTML tags are not case sensitive

### Some tags:
1. < h1 > to < h6 >: Heading, h1 define the most important heading, h6 define the least important heading.
2. < p >: Paragraphs
3. < a >: Link
4. < img >: Images
5. < br >: new line

## Attributes
- ***All*** HTML elements can have attributes
- Attributes provide additional information about elements
- Attributes are always specified in the ***start tag***
- Attributes usually come in name/value pairs like: ***name="value"***

## reference
(https://www.w3schools.com/html/default.asp)

# Values, Types, and Operators

## reference

# Functions

## reference

# Objects, Arrays, and Classes

## reference

# Anonymous Functions

## reference

# Modules

## reference

# Asynchronous Programming

## reference

# Unit Testing with Jest

## reference