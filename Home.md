# Welcome to the pixel-editor wiki!

This wiki aims to contain a (kind of) documentation for the code on this repository.

## Basic structure of the code

The editor is divided into multiple files, that are loaded in [pixel-editor.js](pixel-editor). Most of the files take care of a single area of concern: for example, [ToolManager](ToolManager.js) contains the code used to handle the generic operations and data for the canvas tools, while [Dialogue](Dialogue.js) contains the implementation of all the popup window-related functions.

Other files, instead, contain functions of generic utility (most notably [Utility](Utility.js)). [Color](Color.js) contains both the definition of the class Color (used to represent a color) and a few convertion functions, in order to avoid inconsistencies.

## Current state of the editor

The app has been refactored. Previously, each script implemented a function, but data and functions weren't properly grouped. A refactoring has been necessary in order to make the editor more scalable and contributor-friendly: despite this, there may still be some parts that are either inefficient or architecturally bad. We encourage you to open an issue to talk about that or to make a pull request to fix anything you don't like.

## A roadmap to get familiar with the app

The code isn't extremly big but still not that autoexplicative. Most of the code is commented, some aren't (and if you don't understand something we encourage you to open an issue), so here's a list of pages that should help you understand how the editor works.
After giving it a read, we suggest that you start by working on an existing issue (it can be anything you feel comfortable with, really). If you'd like to contribute by implementing a new feature, we ask you to kindly open an issue to discuss first.

* [General structure](structure)
* [Events](Events)
* [Input](Input)
* [File](File)
* [LayerList](Layerlist) and [Layer](Layer)
* [ToolManager](ToolManager), [Tool](Tool) and its direct children [ResizableTool](ResizableTool) and [SelectionTool](SelectionTool)

The rest of the editor should become easier to understand once you're familiar with the main concepts listed above. If you think a certain file or feature is hard to understand or if you have any suggestions to improve this wiki, feel free to open an issue or make a pull request.