# Letter3D

![Letter3D](https://github.com/FreddieRa/p5.3D/blob/master/assets/letter3D.png)

The first of the available implementations is `Letter3D`. It does exactly what it says and renders given characters in 3D. It can take anything that can be passed into the P2D `text()` function (e.g. a, ☺, 千, 漢, and so on).

Each implementation is defined by its `this.create()`. This is where the p5.graphic to be parsed and rendered is created. In the case of `Letter3D`, this involves creating a graphic and drawing the letter with `text()` after it has been centred. 

It also overwrites `Object3D`'s `modX()` function to draw it on its left-most edge instead of it's actual centre. This is done to allow proper kerning in `Word3D`. Because of this, if you want to draw a single character I would actually recommend using `Word3D` instead.

(I am about to begin experimenting with `Word3D` to see if I can consolidate `Word3D` and `Letter3D`, so it is possible `Letter3D` may be deprecated in the future, but its functionality will always be available through `Word3D`).

## Usage
An instance should be created in `setup()` after the canvas has been created like this:
```javascript
letterObject = new Letter3D(
  letter,          // The actual character that you want to draw (anything that can be passed into "text()")
  depth,           // How thick the 3D rendered letter is (i.e. how many cube pixels of size "size" it is on z-axis)  
  size,            // The size of a unit "box()" making up part of the letter  
  resolution,      // The size of the canvas it renders the letter on (higher is more detailed, 20-30 is a good range)  
  bevelled,        // [OPTIONAL, default = true] Gives the bevelled, embossed 3D look (as seen in screenshot)  
  font,            // [OPTIONAL, default = "Georgia"] Gives the font uses, can be any default ones or anything added  
  style            // [OPTIONAL, default = BOLD] Gives the chosen style out of BOLD, NORMAL, ITALIC  
)
```

To render it you then call it in `draw()` like this:
```javascript
letterObject.show()
```

## Code

```javascript

p5.prototype.Letter3D = function(letter, depth, size, resolution, bevelled = true, font = "Georgia", style = BOLD) {
    this.letter = letter;
    this.font = font;
    this.style = style;

    this.create = function() {
        // Create the 2D graphic
        var graphic = createGraphics(this.resX, this.resY);
        // Draw the given character in the centre
        graphic.textAlign(CENTER, CENTER);
        graphic.textSize(this.resX * 6 / 5);
        graphic.textFont(this.font);
        graphic.textStyle(this.style);
        graphic.background(255);
        graphic.text(this.letter, graphic.width / 2, graphic.height / 2);

        return graphic;
    }

    // Load in attributes and functions from Object3D
    p5.prototype.Object3D.call(this, depth, size, resolution, bevelled);
    // Create the array using its own "create()" and Object3D's "toArray()"
    this.array = this.toArray(this.create());
    this.rects = p5.prototype.getRects(this.array, this.bevelled);

    // Custom "modX()"" function so that Word3D can centre letters properly
    this.modX = function() {
        return this.edges[0]
    }
};
```