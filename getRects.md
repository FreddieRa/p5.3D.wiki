# getRects()

This is the fuction that separates this library from simply rendering everything with cubes, and makes it efficient enough to display things at 50 fps instead of 5.

This function is a very slight adaptation of the excellent code provided by "[jo_va](https://stackoverflow.com/users/9325419/jo-va)" on StackOverflow, so a big thanks to him here.

It is designed to find the coordinates of the minimal number of rectangles required to cover a 2D array of 1s. It is a greedy algorithm however, so is not guaranteed to find the minimum, but does more than well enough for these purposes.

(If you want to see the rectangles it creates, add a modifier of `0.8` to the sizes of the dimensions of the box drawn in the `show()` function of `Object3D`)

## Code

```javascript
p5.prototype.getRects = function(array, bevel) {
    var mat = array;

    // Creates a 2D array filled with 0s the same dimensions as the passed
    // in array
    var inner = Array(mat.length).fill(0).map(x => Array(mat.length).fill(0));
    var rects = [];

    if (bevel) {
        for (var x = 0; x < mat.length; x++) {
            for (var y = 0; y < mat.length; y++) {
                // Makes sure it isn't on any of the edges since that would
                // cause the next check to break
                var notEdge = (x > 0 &&
                               y > 0 &&
                               x < (mat.length - 1) &&
                               y < (mat.length - 1)
                              );
                              
                // Checks to see if it has pixels on every side
                var surrounded = (notEdge &&
                                  mat[x - 1][y] &&
                                  mat[x + 1][y] &&
                                  mat[x][y - 1] &&
                                  mat[x][y + 1]
                                );

                if (surrounded) {
                    inner[x][y] = 1;
                }
            }
        }
        for (var item of getRects1(inner)) {
            // This is used later to make the inner ones even thicker
            // to give the bevelled look
            item.b = 1.5;
            rects.push(item);
        }
    }
    for (var item of getRects1(array)) {
        item.b = 1;
        rects.push(item);
    }

    return rects;
}

function getRects1(array) {
    // Coordinates are done as (x,y) but actually indexing an array like 
    // this is [y][x], so the array is transposed
    var mat = array[0].map((col, i) => array.map(row => row[i]));

    const W = mat[0].length;
    const H = mat.length;

    // get the area covered by rectangles
    let totalRectArea = 0;
    for (let i = 0; i < W; ++i) {
        for (let j = 0; j < H; ++j) {
            totalRectArea += mat[j][i] > 0 ? 1 : 0;
        }
    }

    const rects = [];
    let rectArea = 0;

    // find all rectangle until their area matches the total
    while (rectArea < totalRectArea) {
        const rect = findNextRect();
        rects.push(rect);
        markRect(rect);
        rectArea += (rect.x2 - rect.x1 + 1) * (rect.y2 - rect.y1 + 1);
    }

    function findNextRect() {
        // find top left corner
        let foundCorner = false;
        const rect = {
            x1: 0,
            x2: W - 1,
            y1: 0,
            y2: H - 1
        };
        for (let i = 0; i < W; ++i) {
            for (let j = 0; j < H; ++j) {
                if (mat[j][i] === 1) {
                    rect.x1 = i;
                    rect.y1 = j;
                    foundCorner = true;
                    break;
                }
            }
            if (foundCorner) break;
        }
        // find bottom right corner
        for (let i = rect.x1; i <= rect.x2; ++i) {
            if (mat[rect.y1][i] !== 1) {
                rect.x2 = i - 1;
                return rect;
            }
            for (let j = rect.y1; j <= rect.y2; ++j) {
                if (mat[j][i] !== 1) {
                    rect.y2 = j - 1;
                    break;
                }
            }
        }
        return rect;
    }

    // mark rectangle so won't be counted again
    function markRect({
        x1,
        y1,
        x2,
        y2
    }) {
        for (let i = x1; i <= x2; ++i) {
            for (let j = y1; j <= y2; ++j) {
                mat[j][i] = 2;
            }
        }
    }
    return rects;
};
```