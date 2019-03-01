# Word3D

![Word3D](https://github.com/FreddieRa/p5.3D/blob/master/assets/word3D.png)

`Word3D` is the text-implementation of `Object3D`. It can render anything that can be drawn using `text()` normally, and automatically provides kerning to make it easier to read. It can use any style and font that is included by default in the 2D rendering engine.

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
p5.prototype.Word3D = function(string, depth, size, resolution, bevelled = true, font = "Times New Roman", style = BOLD) {
	// Adds spaces for kerning
	this.string = string.split("").join(String.fromCharCode(8202));
	this.stringLength = string.length;
	this.font = font;
	this.style = style;
	this.threshold = 160; // Magic number, works well for text

	this.create = function() {
		// Create the 2D graphic
		var graphic = createGraphics(this.resX*this.stringLength, this.resY);
		// Draw the given string in the centre
		graphic.textAlign(CENTER, CENTER);
		graphic.textSize(this.resX * 6 / 5);
		graphic.textFont(font);
		graphic.textStyle(style);
		graphic.background(255);
		graphic.text(this.string, graphic.width / 2, graphic.height / 2);

		return graphic;
	}

	p5.prototype.Object3D.call(this, depth, size, resolution, bevelled, this.threshold);
	this.array = this.toArray(this.create());
	this.rects = p5.prototype.getRects(this.array, this.bevelled);

	this.modX = function() {
		return (this.resX*this.stringLength / 2)
	}
};
```