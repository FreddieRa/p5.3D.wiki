# Picture3D

![Picture3D](https://user-images.githubusercontent.com/14854492/53637512-3efc0c80-3c1b-11e9-9228-9f5110cb43a1.png)

The second actual implementation of `Object3D`, this is used to render `p5.Image` objects in 3D.

It works by drawing the specified image on a graphic and passing that up, but since images can have differing heights and widths, resolution works a bit differently. Instead of being the size of the canvas created like in `Letter3D`, it instead works like a scaling factor. 

If the image is 600x300, and the resolution is 0.3, it will create a canvas 200x100 and scale the image accordingly. This is done to reduce the time it takes to create the Picture3D object, but if resolution is set to 1, no detail will be lost.

In order for the whole image to be drawn, the image should be loaded in the `preload()` function.

## Usage
An instance should be created in `setup()` after the canvas has been created like this:
```javascript
pictureObject = createPicture3D(
  picture,      // The p5.Image object created from "loadImage()"
  depth,        // How thick the 3D rendered image is (i.e. how many cube pixels of size "size" it is on z-axis)  
  size,         // The size of a unit "box()" making up part of the image  
  resolution,   // A scaling factor (0.1 scales the image by 0.1 to reduce detail, 1 is the full scale, 0.4 is a good default) 
  bevelled,     // [OPTIONAL, default = true] Gives the bevelled, embossed 3D look (as seen in screenshot)  
)
```

To render it you then call it in `draw()` like this:
```javascript
pictureObject.show()
```

## Code

```javascript
p5.prototype.Picture3D = function(p, picture, depth, size, resolution, bevelled = false) {
    this.picture = picture; // Letter
    this.threshold = 60; // Magic number good for images

    this.create = function() {
        // Create the 2D graphic
        var graphic = p.createGraphics(this.resX, this.resY);

        // Draw the given picture in the corner
        graphic.background(255, 255, 255, 255);
        graphic.image(this.picture, -1, -1, this.resX, this.resY);

        return graphic;
    }

    p5.prototype.Object3D.call(this, p, depth, size, resolution, bevelled, this.threshold);

    // Redefine the resolution as a scaling of the width and height
    this.resX = int(this.picture.width*resolution);
    this.resY = int(this.picture.height*resolution);

    // Create the array using its own "create()" and Object3D's "toArray()"
    this.array = this.toArray(this.create(), 1);
    this.rects = p5.prototype.getRects(this.array, this.bevelled);
}

p5.prototype.createPicture3D = function(picture, depth = 6, size = 10, resolution = 50, bevelled = false) {
    return new p5.prototype.Picture3D(p = this, picture, depth, size, resolution, bevelled = false);
}
```