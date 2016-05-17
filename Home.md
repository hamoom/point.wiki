# Point Documentation

## Installation.

Grab `point.lua` from the `lib` folder into your project and include it.

`local point = require("point")`

That's it!  Ready to go.

## Creating A Point.

You can create a new point from a set of x and y coordinates.  An object, or by adding two points, or two sets of coordinates together.

***

**point.new(object)** or **point.new(x,y)**

Create a point based on object's coordinates or by manually inputting x,y.

***

**point.newFromAddition(object1, object2)** or **point.newFromAddition(x,y,x,y)**

Create a point by adding two different object's coordinates or by adding two sets of x,y coordinates.

***

**point.newFromSubtraction(object1, object2)** or **point.newFromSubtraction(x,y,x,y)**

Create a point by subtracting two different object's coordinates or by adding two sets of x,y coordinates.

***

**point.newFromMultiplication(object1, object2)** or **point.newFromMultiplication(x,y,x,y)**

Create a point by multiplying two different object's coordinates or by adding two sets of x,y coordinates.

***

**point.newFromDivision(object1, object2)** or **point.newFromDivision(x,y,x,y)**

Create a point by dividing two different object's coordinates or by adding two sets of x,y coordinates.

***

**point.newFromDivision(object1, object2)** or **point.newFromDivision(x,y,x,y)**

Create a point by dividing two different object's coordinates or by adding two sets of x,y coordinates.

***

**point.newFromAng(angle)**

Create a normalized point using an angle.

***

**point.newFromAngRad(radians)**

Create a normalized point using an angle in radians.

***

## Mutating Functions
(execute these on an existing point object)

**yourPoint:setPosition(object)** or **yourPoint:setPosition(x,y)**

Overwrites existing x,y coordinates using an object or x,y coordinates.

***

**yourPoint:add(object)** or **yourPoint:add(x,y)**

Add to existing point using another object, or x,y coordinates.

***


**yourPoint:subtract(object)** or **yourPoint:subtract(x,y)**

Subtract from existing point using another object, or x,y coordinates.

***

**yourPoint:multiply(object)** or **yourPoint:multiply(x,y)**

Multiply existing point using another object, or x,y coordinates.

***

**yourPoint:divide(object)** or **yourPoint:divide(x,y)**

Divide existing point using another object, or x,y coordinates.

***

**yourPoint:normalize()**

Makes point normalized.  Useful for vector math.

***

**yourPoint:rounded()**

Rounds x,y coordinates.

***

## Return Values From Point Object

**yourPoint:length()**

Uses pythagorean theorem to get length of coordinates,

***

**yourPoint:distanceTo(object) or yourPoint:distanceTo(x,y)**

Returns the distance between two points.  

***

**yourPoint:angle()**

Returns the angle of a point.

***

**yourPoint:angleRad()**

Returns the angle of a point in radians.

***

**yourPoint:getPosition()**

Returns x,y position from a point. Example Usage: `object.x, object.y = yourPoint:getPosition()`

***


**yourPoint:getPositionRounded()**

Returns rounded x,y position from a point. Example Usage: `object.x, object.y = yourPoint:getPositionRounded()`

***

## Misc Functionality

**point.shortestAngleBetween(angle1, angle2)**  (Static function)

Pass in two angles to get the shortest angle between them.  Does not use an existing point object.  Call as static function.

***

**yourPoint:print()**

Print the x and y coordinates to the console.

***
