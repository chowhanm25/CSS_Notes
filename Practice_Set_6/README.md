# Practice Set 6: Flexbox and media queries

Revision notes by Munna Chowhan

## What is on the page
A nav bar, a centered maple leaf picture, three boxes and a "Media Box".

## Flexbox
- `display: flex;` puts the children in a row.
- `justify-content: space-around;` spaces them from left to right.
- `align-items: center;` centers them from top to bottom.
- `flex-shrink: 0;` stops a box from getting smaller.

## Media queries
| Screen width | Media Box color |
|---|---|
| below 300px | blanched almond (default) |
| 300px to 400px | red |
| 401px and more | blue |

## Remember
The nav links are still blue and underlined, because links have their own default style. Style the links directly:

```css
nav a {
    text-decoration: none;
    color: inherit;
}
```

## To try next
Add `flex-grow: 1;` to `#box3`, so only the third box grows to fill the free space.
