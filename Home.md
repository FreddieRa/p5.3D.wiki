# Welcome to the P5.3D Wiki!

This is a library for use with the WebGL renderer in p5.js.

![P5.3D](https://user-images.githubusercontent.com/14854492/53637511-3efc0c80-3c1b-11e9-946c-7be4a2863d75.png)

## How It Works

It builds up a shape by first converting the pixels of a p5.graphics object into a 2D array of 1s and 0s, with 1s for black pixels (actually anything with an RGB value of [60,60,60] or less to allow for smoother results), and 0s for white.

It then uses the "getRects()" function to find the smallest number of rectangles required to perfectly cover this area, and then assembles this out of WebGl "box()"s. This means it runs roughly 10x faster than assembling it with each pixel represented as a unit box, and scales much better too.

Note: I recommend the built in `normalMaterial()` for displaying these, but all the others work too

## Functions

 - [Word3D](https://github.com/FreddieRa/p5.3D/wiki/Word3D)
 - [Picture3D](https://github.com/FreddieRa/p5.3D/wiki/Picture3D)
 - [Canvas3D](https://github.com/FreddieRa/p5.3D/wiki/Canvas3D)

## Base Class

 - [Object3D](https://github.com/FreddieRa/p5.3D/wiki/Object3D)

## Additional Functions

 - [getRects()](https://github.com/FreddieRa/p5.3D/wiki/getRects)

Feel free to post an issue for requested features, bugs, or help creating your own implementations.