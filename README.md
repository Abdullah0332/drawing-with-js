# Drawing with JavaScript

A static drawing page that uses the HTML canvas element and plain JavaScript.

## Features

- Freehand drawing with the mouse on a full-window canvas
- Five colors: black, red, yellow, green and white
- `clear` button to empty the canvas
- `save` button to download the drawing as `sketch.png`

## Project structure

```
index.html   canvas, color swatches and buttons
style.css    styles
main.js      drawing, color, clear and save logic
```

## Getting started

There is nothing to install. Open `index.html` in a browser.

## Status and limitations

- Learning project from 2021.
- Only mouse events are handled, so touch screens are not supported.
- The canvas size is set when the page loads and does not follow window resizing.
