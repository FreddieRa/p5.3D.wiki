# Word3D

![Word3D](https://github.com/FreddieRa/p5.3D/blob/master/assets/word3D.png)

This is not inherited from `Object3D` like the others. This instead works as a wrapper and organiser for a number of Letter3D objects*. The `Word3D` object provides proper kerning and spacing for letters, and `Letter3D` is designed to be used in `Word3D`, so I recommend using `Word3D` even for single characters.

`*` I am about to begin experimenting with `Word3D` to see if I can consolidate `Word3D` and `Letter3D`, so it is possible `Letter3D` may be deprecated in the future, but its functionality will always be available through `Word3D`.

Example: https://www.openprocessing.org/sketch/669863
(Note: This does not use the actual code specified below since this was written early in development, but the result is the same so can demonstrate the end product)

## Usage
An instance should be created in `setup()` after the canvas has been created like this:
```javascript
wordObject = new Word3D(
  string,       // The actual character that you want to draw (anything that can be passed into "text()")
  depth,        // How thick the 3D rendered letter is (i.e. how many cube pixels of size "size" it is on z-axis)  
  size,         // The size of a unit "box()" making up part of the letter  
  resolution,   // The size of the canvas it renders the letter on (higher is more detailed, 20-30 is a good range)  
  bevelled,     // [OPTIONAL, default = true] Gives the bevelled, embossed 3D look (as seen in screenshot)  
  font,         // [OPTIONAL, default = "Georgia"] Gives the font uses, can be any default ones or anything added  
  style         // [OPTIONAL, default = BOLD] Gives the chosen style out of BOLD, NORMAL, ITALIC  
)
```

To render it you then call it in `draw()` like this:
```javascript
wordObject.show()
```

## Code

```javascript
p5.prototype.Word3D = function(string, depth, size, resolution, bevelled = true, font = "Georgia", style = BOLD) {
    this.string = string;
    this.depth = depth;
    this.size = size;
    this.res = resolution;
    this.bevelled = bevelled;
    this.font = font;
    this.style = style;
    this.width = 0;

    this.create = function() {
        var array = [];
        this.width = 0;
        for (var i = 0; i < string.length; i++) {
            var temp = new p5.prototype.Letter3D(
                string[i], this.depth, this.size, this.res, this.bevelled, this.font, this.style
            );
            this.width += temp.width;
            array.push(temp);
        }
        return array;
    }

    this.letters = this.create();

    this.setText = function(string) {
        this.string = string;
        this.create();
    }

    this.show = function() {
        push();
        translate(-this.width * this.size * 0.5, 0, 0); // Centre the word
        for (var letter of this.letters) {
            letter.show();
            // Kerning to make sure that each letter is close to one another
            translate((letter.width) * this.size, 0, 0);
        }
        pop();
    }
}
```