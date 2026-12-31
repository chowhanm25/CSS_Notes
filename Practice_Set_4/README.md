# Practice Set 4: Box model

Revision notes by Munna Chowhan

## What is on the page
Two boxes and one round button.

## Box model
From inside to outside: content, padding, border, margin.

Both boxes have 100px width and height, 5px padding and a 2px border.

| Box | `box-sizing` | Size on screen |
|---|---|---|
| Box1 | `content-box` | 114px (100 + 10 padding + 4 border) |
| Box2 | `border-box` | 100px (padding and border fit inside) |

Margin is outside this size in both.

## Button
- `padding: 10px 15px;` means 10px top and bottom, 15px left and right.
- `margin: 100px;` adds space on all sides.
- `border-radius: 35px;` is half of 70px, so the button is round.
