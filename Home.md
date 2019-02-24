# Welcome to the P5.3D Wiki!

This is a library for use with the WebGL renderer in p5.js.

![P5.3D](https://openprocessing-usercontent.s3.amazonaws.com/files/user113782/visual669863/hb22e8c75db748b34dda77dbf19996615/P53DImage.png)

## How It Works

It builds up a shape by first converting the pixels of a p5.graphics object into a 2D array of 1s and 0s, with 1s for black pixels (actually anything with an RGB value of [60,60,60] or less to allow for smoother results), and 0s for white.

It then uses the "getRects()" function to find the smallest number of rectangles required to perfectly cover this area, and then assembles this out of WebGl "box()"s. This means it runs roughly 10x faster than assembling it with each pixel represented as a unit box, and scales much better too.

Note: I recommend the built in `normalMaterial()` for displaying these, but all the others work too

## Functions

 - [Letter3D](https://github.com/FreddieRa/p5.3D/wiki/Letter3D)
 - [Word3D](https://github.com/FreddieRa/p5.3D/wiki/Word3D)
 - [Picture3D](https://github.com/FreddieRa/p5.3D/wiki/Picture3D)
 - [Canvas3D](https://github.com/FreddieRa/p5.3D/wiki/Canvas3D)

## Base Class

 - [Object3D](https://github.com/FreddieRa/p5.3D/wiki/Object3D)

## Additional Functions

 - [getRects()](https://github.com/FreddieRa/p5.3D/wiki/getRects)

Feel free to post an issue for requested features, bugs, or help creating your own implementations.