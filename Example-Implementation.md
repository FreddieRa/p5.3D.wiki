# Example Implementation

This shows a possible way of extending `Object3D`, in this case to draw a circle.

# Code 
```javascript
// Remember to work in Instance Mode, the base class needs to take a parameter "p", which is used for P5 calls

p5.prototype.Example3D = function(p, radius, depth, size, resolution, otherParameters, bevelled, optionalParameters){
    // Instantiate variables
    this.radius = radius;
    this.otherParameters = otherParameters;
    this.optionalParameters = optionalParameters;

    // Every implementation needs a "create()" function that returns a p5.graphic
    this.create = function() {
        // For example, this will just create a circle of size "radius"
        // this.resX and this.resY will exist after our call to Object3D
        // Without "p", it will break in Instance Mode
        var graphic = p.createGraphics(this.resX, this.resY);
        graphic.background(255);
        graphic.fill(0);
        graphic.ellipse(graphic.width/2, graphic.height/2, this.radius);
        return graphic;
    }

    // It then needs to call p5.prototype.Object3D to get the rest of its 
    // attributes and methods, remember this needs to have "p" passed in
    p5.prototype.Object3D.call(this, p, depth, size, resolution, bevelled);

    // Redefine the resolution as a scaling factor if you're dealing
    // a canvas that has a different width and height
    
    // this.resX = 100*resolution;
    // this.resY = 100*resolution;

    // Create the array using its own "create()" and Object3D's "toArray()"
    this.array = this.toArray(this.create());
    // Create the array of rectangles using the "getRects()" function
    this.rects = p5.prototype.getRects(this.array, this.bevelled);
}

// You then need to have a function that calls that base class and passes in the sketch "p" which is in "this"
p5.prototype.createExample3D = function(radius, depth, size, resolution, otherParameters, bevelled, optionalParameters) {
    return new p5.prototype.Example3D(p = this, radius, depth, size, resolution, otherParameters, bevelled, optionalParameters);
}
```