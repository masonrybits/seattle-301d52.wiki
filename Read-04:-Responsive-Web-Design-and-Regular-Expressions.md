`grid-column` is a shorthand property that can accept both 'grid-column-start' and 'grid-column-end'  at once, separated by a slash.

`grid-row` is a shorthand property that can accept both 'grid-row-start' and 'grid-row-end'  at once, separated by a slash.

`grid-area` accepts four values separated by slashes: `grid-row-start`, `grid-column-start`, `grid-row-end`, followed by `grid-column-end`.

Grid items are automatically placed according to their `order` in the source code. We can override this using the order property. By default, all grid items have an order of 0, but this can be set to any positive or negative value.

Grid also introduces a new unit, the fractional fr. Each fr unit allocates one share of the available space. 

`grid-template` is a shorthand property that combines `grid-template-rows` and `grid-template-columns`.

