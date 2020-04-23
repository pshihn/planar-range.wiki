A custom-element akin to HTML's standard input range. Instead of one thumb that moves linearly, this element can have as many thumbs as required, and they move in two dimensions. The element supports all pointer devices.

Each thumb is represented as a *\<planar-range-thumb\>* custom-element and can have an `x` and `y` value. The values are always between `0` and `1`. 

## Playground

Here are some glitch playgrounds you can remix to play with the element

[Basic range element](https://glitch.com/~planar-range-basic)

[Styled element with multiple thumbs](https://glitch.com/~planar-range-styled)

[A bezier curve creator using planar-range element](https://glitch.com/~planar-range-bezier)

[Color picker using planar-range element](https://glitch.com/~planar-range-color)

#### Playground of constraint examples

[Keep thumb within a circle](https://glitch.com/~planar-range-disc)

[Thumb only moves on the circle's perimeter](https://glitch.com/~planar-range-circle)

[Thumb restricted in a triangle](https://glitch.com/~planar-range-triangle)

[Multi-restriction color picker](https://glitch.com/~planar-range-triangle-colors)


## *\<planar-range-thumb\>*  [PlanarRangeThumb]

This element represents the thumb. You would add this as a child of the planar-range element. You can add as many thumbs as you need. 

```javascript
<planar-range>
  <planar-range-thumb name="p1" x="0" y="0"></planar-range-thumb>
  <planar-range-thumb name="p2" x="0.2" y="0.2"></planar-range-thumb>
  <planar-range-thumb name="p3" x="0.8" y="0.8"></planar-range-thumb>
</planar-range>
```

### Attributes

**x**: The numeric `x` value of the thumb. The range is between `[0, 1]`. 

**y**: The numeric `y` value of the thumb. The range is between `[0, 1]`. 

**name**: A string naming this particular thumb.

### Properties

**x**: The numeric `x` value of the thumb. The range is between `[0, 1]`. 

**y**: The numeric `y` value of the thumb. The range is between `[0, 1]`. 

**value**: A 2D array of `[x, y]` value. e.g. `thumb.value = [0.2, 0.6];`

### Events

The thumb fires a `change` event when the thumb is moved by the user. The change event is a CustomEvent. The `event.detail` object contains the `x`, `y`, and the `name` of the thumb.

This event is composed and it bubbles, which means you can catch it at the *<planar-range>* element for all the thumbs.

### Styling

Each thumb can be styled and sized via CSS. e.g.:

```css
planar-range-thumb {
  width: 15px;
  height: 15px;
  border: 2px solid white;
  background: orange;
}
```

## *\<planar-range\>*  [PlanarRange]

This is the main range element. 

## Properties

**values**: An array of values, each representing a thumb. Each value object contains the `x`, `y`, and the `name` of the thumb.

##validator**: A function that is called to validate the position of thumb. This is used when designing constraints for a thumb's movement. See constraints section below. 

## Styling

By default <planar-range> is a square inline-block element with a border. It doesn't have to be a square, could be any rectangular size. It can be styled using CSS

```css
planar-range {
  border: none;
  background: pink;
  width: 500px;
  height: 200px;
}
```

## Constraints

If you want to restrict the movement of a thumb to only certain parts, let's say only within a circle; you can provide a _validator_ function  to the planar range. The signature of the function looks like this:

```typescript
(point: [number, number], previous: [number, number], name: string | null) => [number, number]
```

You're passed in the point where the thumb would like to move to, the previous value of the thumb position, and the name of the thumb. The function returns what the effective position should be.

So, if you want a the thumb to remain within a circle, you would check if the _point_ is within the desired circle. If _point_ is in the circle, return the _point_ itself. Else return _previous_ point indicating the value should not change. You could also return an interpolated value, 

```javascript
range.validator = (point) => {
  // circle centered at 0.5, 0.5 with a radius of 0.5
  const dist = Math.sqrt(Math.pow(point[0] - 0.5, 2) + Math.pow(point[1] - 0.5, 2));
  if (dist < 0.5) {
    return point;
  }
  // interpolate value on the thumb based on angle
  const alpha = Math.atan2(point[1] - 0.5, point[0] - 0.5);
  return [0.5 + 0.5 * Math.cos(alpha), 0.5 + 0.5 * Math.sin(alpha)];
};
```

Example of when you want the thumb to move along a ring:

```javascript
range.validator = (point) => {
  // ring centered at 0.5, 0.5 with a radius of 0.5
  const alpha = Math.atan2(point[1] - 0.5, point[0] - 0.5);
  return [0.5 + 0.5 * Math.cos(alpha), 0.5 + 0.5 * Math.sin(alpha)];
};
```

Example of when you want the thumb to be restricted to within a triangle:

```javascript
range.validator = (point, prevPoint) => {
  const [x, y] = point.map((d) => d * 300);
  if (isInTriangle([x, y])) {
    return point;
  }
  return prevPoint;
};
```

All of these examples and more are available as glitch examples for you to play with.

#### Playground of constraint examples

[Keep thumb within a circle](https://glitch.com/~planar-range-disc)

[Thumb only moves on the circle's perimeter](https://glitch.com/~planar-range-circle)

[Thumb restricted in a triangle](https://glitch.com/~planar-range-triangle)

[Multi-restriction color picker](https://glitch.com/~planar-range-triangle-colors)
