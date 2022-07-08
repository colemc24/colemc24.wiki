### [Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

Flexbox uses an axis system to position elements relative to one another and the axes. The 2 axes uses are called the ***Main Axis*** and the ***Cross Axis***.

### Main Axis
 - Primary axis of container (`flex container`) along which flex items are laid out.
 - Not always horizontal, depends on `flex-direction` property.
 - Main Start/End
   - Flex items are placed with the container from `main-start` to `main-end`.
 - Main Size (vector)
   - Length of a flex item's side that lies in the `main axis` direction.
   - Scalar quantity in direction of `main axis`.

### Cross Axis
 - Secondary axis of container, perpendicular to `main axis`
 - Direction depends on `main axis` direction
 - Cross Start/End
   - Items fill the container from start side to end side.
 - Cross Size (vector)
   - Length of a flex item's side that lies in the `cross axis` direction.
   - Scalar quantity in direction of `cross axis`.
