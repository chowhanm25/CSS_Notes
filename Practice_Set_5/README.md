# Practice Set 5: Display and position

Revision notes by Munna Chowhan

## What is on the page
A header with nav links, a green circle, four boxes and a footer.

## Key CSS
- `border-radius: 50%;` turns a square div into a circle.
- `display: inline-block;` puts boxes side by side and keeps their width and height.
- `position: absolute;` takes Box 2 out of the normal flow. `left: 20px` moves it over Box 1, and Box 3 moves into its old place.
- `z-index: 2;` draws Box 2 on top.
- `position: fixed;` keeps Box 4 and the footer in place while you scroll.

## Remember
`z-index` does nothing on a normal (`static`) block. Give it a position first.
