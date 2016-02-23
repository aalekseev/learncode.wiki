# Flexbox magic

Each flex box starts with:
`display: flex;`

There we have a flex-container and a flex-items

## justify-content
- flex-start: items align to the left side
- flex-end: items align to the right side
- center: items align to the center
- space-between: items display with equal spacing between them
- space-around: items display with equal spacing around them

## align-items
- flex-start: items align to the top of the container
- flex-end: items align to the bottom of the container
- center: items align at the vertical center
- baseline: items display at the baseline (bottom of text in each item)
- stretch: items strtched to fit the container **(default)**

## flex-direction
- row: items placed as text direction **(default)**
- row-reverse: opposite to text direction
- column: items placed top to bottom
- column-reverse: items places bottom to top

> when you set the direction to a reversed row or column, start and end are also reversed.
> when the flex direction is a column, justify-content changes to the vertical and align-items to the horizontal.

## order
By default, items have a value of 0
```.yellow {
order: 1
}```
all other items have by default value of 0, so when we declare some item with walue 1 it will be like this - `-1 0 0 0 0 0 0 0 1`
## align-self
This property accepts the same values as align-items and its value for the specific item.
## flex-wrap
- nowrap: every item is fir to a single line
- wrap: items wrap around to additional lines
- wrap-reverse: items wrap around to additional lines in reverse
## flex-flow
combines flex-direction flex-wrap separated by space

`flex-flow: row wrap;`
## align-content
specifies how multiple lines are spaces apart from each other
- flex-start: lines are packed at the top of the container
- flex-end: lines are packed at the bottom of the container
- center: lines are packed at the vertical center of the container
- space-between: lines display with equal spacing around them
- stretch: lines are stretched to fit the container **(default)**

## flexbox sizing
each flex-item can have `flex` property

`flex: 1` make flex items distribute evently on whole weight

when there is an extra space or there is not enought space. flex property - is a proportion.

- flex-grow: whn there is extra space **default = 0** when there is extra room, do not do anything 
- flex-shrink: how much of myself should i give up in proportion 
- flex-basis: basis width in pixels or whatever

**flex: 1** is shortcut to flex: flex-grow flex-shrink flex-basis

nice hack:
```.box1 { flex-grow: 1; flex-basis: 400px;}
.box2 { flex-basis: 400px; }```
the right side will always be 400px, while left part will be consuming all left space

> media
> `@media all and (max-width:500px) {}`
> `@media all and (max-width:1000px) {}`

`.wrapper {max-width: 1000px; margin: 0 auto;}`

`*, *:before, *:after {box-sizing: border-box;}`

```
.content {
    overflow-y: scroll;
    -webkit-overflow-scrolling: touch;
}```