# Object3D

This is the core class that everything else is built on. Since it has no `create()` function of it's own, it cannot be used in and of itself. It relies on being called by implementations such as Letter3D, Picture3D and Canvas3D.

The code is commented and explains how it works, but it creates a series of rectangles representing the black pixels in a given `p5.graphic` object, and renders them using the WebGL `box()` function.

#  Code 

```javascript
p5.prototype.Object3D = function(p, depth, size, resolution, bevelled, threshold) {
    this.depth = depth; // Depth in the z axis
    this.size = size; // Size that each "pixel" (cube) is
    this.resX = resolution; // Size of graphic on which it's rendered (x-axis)
    this.resY = resolution; // Size of graphic on which it's rendered (y-axis)
    this.bevelled = bevelled; // Whether or not it has the inner emboss for 3D
    this.threshold = threshold; // Lightest grey accepted as pixel

    this.edges = [this.resX, 0] // Index of left and right-most pixel
    this.width = 0; // Total width of actual result (not including white pixels)

    this.toArray = function(graphic, mod = 0) {
        var array = [];
        graphic.loadPixels();
        // Put all of the non-white pixels in an array as 1s
        // Mod needed for images otherwise they get a trailing line of pixels
        for (var x = 0; x < graphic.width - mod; x++) {
            array.push([]);
            for (var y = 0; y < graphic.height - mod; y++) {
                if (graphic.get(x, y)[0] <= this.threshold) {
                    array[x].push(1);
                    // Update edges
                    this.edges[0] = x < this.edges[0] ? x : this.edges[0];
                    this.edges[1] = x > this.edges[1] ? x : this.edges[1];
                } else {
                    array[x].push(0);
                }
            }
        }

        return array;
    }

    // modX, modY, and modZ are needed so implementations can customise how
    // they're displayed, or add effects

    this.modX = function(Rect) {
        return (this.resX / 2);
    }

    this.modY = function(Rect) {
        return (this.resY / 2);
    }
	
    this.modZ = function(Rect) {
	return (0);
    }

    // this.rects doesn't exist in the base implementation, it's created by
    // the child class (this means that something cannot be a pure Object3D)
    this.show = function() {
        p.push();
        for (var Rect of this.rects) {
            var w = Rect.x2 - Rect.x1 + 1;
            var h = Rect.y2 - Rect.y1 + 1;
            var xPos = Rect.x1 + w / 2 - this.modX(Rect);
            var yPos = Rect.y1 + h / 2 - this.modY(Rect);
	        var zPos = - this.modZ(Rect);

            p.push();
            p.normalMaterial();
            p.translate(xPos * this.size, yPos * this.size, zPos * this.size);
            // Rect.b here is either 1 or 1.5, depending on whether bevelled is true
            p.box(w * this.size, h * this.size, this.depth * this.size * Rect.b);
            p.pop();
        }
        p.pop();
    }
};
```