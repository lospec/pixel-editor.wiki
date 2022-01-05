**pixel-editor.js** is the file that references all the scripts needed to make the editor work. In addition, it contains a few utilities used to:
* Do some light setup of certain components
* Check for URL parameters so that the "open in pixel editor" feature used in the [Lospec palette list](https://lospec.com/palette-list) can be implemented
* Warn the user to save their work before leaving the editor
* Show the user compatibility warnings depending on the browser they're using

## Dependencies

When adding a line to pixel-editor.js, it's important to keep track of the dependencies between the file you're trying to add and the ones already there. For example, ColorPicker.js instantiates objects of type Color in order to work, so Color.js should be referenced before ColorPicker.js in the file pixel-editor.js.