*\<planar-range\>* is a custom-element akin to HTML's standard input range. Instead of one thumb that moves linearly, this element can have as many thumbs as required, and they move in two dimensions. The element supports all pointer devices.

Each thumb is represented as a *\<planar-range-thumb\>* custom-element and can have an `x` and `y` value. The values are always between `0` and `1`. 

## Playground

Here are some glitch playgrounds you can remix to play with the element

[Basic range element](https://glitch.com/~planar-range-basic)

[Styled element with multiple thumbs](https://glitch.com/~planar-range-styled)

[A bezier curve creator using planar-range element](https://glitch.com/~planar-range-bezier)

[Color picker using planar-range element](https://glitch.com/~planar-range-color)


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