# Word3D

![Word3D](https://user-images.githubusercontent.com/14854492/53637513-3efc0c80-3c1b-11e9-98a1-1464d906389e.png)

The first of the available implementations is `Word3D`. It does exactly what it says and renders given characters in 3D. It can take anything that can be passed into the P2D `text()` function (e.g. a, ☺, 千, 漢, and so on).

Each implementation is defined by its `this.create()`. This is where the `p5.graphic` to be parsed and rendered is created. In the case of `Word3D`, this involves creating a graphic and drawing the string with `text()` after it has been centred.

It also overwrites `Object3D`'s `modX()` function to draw it centrally since it changes its size based on the length of the string.

Example: https://www.openprocessing.org/sketch/669863
(Note: This does not use the actual code specified below since this was written early in development, but the result is the same so can demonstrate the end product)

## Usage
An instance should be created in `setup()` after the canvas has been created like this:
```javascript
wordObject = createWord3D(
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
p5.prototype.Word3D = function(p, string, depth, size , resolution, bevelled, font, style) {
	// Adds spaces for kerning
	this.string = string.split("").join(String.fromCharCode(8202));
	this.stringLength = string.length;
	this.font = font;
	this.style = style;
	this.threshold = 160; // Magic number, works well for text

	this.create = function() {
		// Create the 2D graphic
		var graphic = p.createGraphics(this.resX*this.stringLength, this.resY);
		// Draw the given string in the centre
		graphic.textAlign("center", "center");
		graphic.textSize(this.resX);
		graphic.textFont(font);
		graphic.textStyle(style);
		graphic.background(255);
		graphic.text(this.string, graphic.width / 2, graphic.height / 2);

		return graphic;
	}

	p5.prototype.Object3D.call(this, p, depth, size, resolution, bevelled, this.threshold);
	this.array = this.toArray(this.create());
	this.rects = p5.prototype.getRects(this.array, this.bevelled);

	this.modX = function() {
		return (this.resX*this.stringLength / 2)
	}
};

p5.prototype.createWord3D = function(string, depth = 6, size = 10, resolution = 50, bevelled = true, font = "Times New Roman", style = "bold") {
    return new p5.prototype.Word3D(p = this, string, depth, size, resolution, bevelled, font, style);
};
```