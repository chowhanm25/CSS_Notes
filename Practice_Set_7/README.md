# Practice Set 7: Animation

Revision notes by Munna Chowhan

## What is on the page
A progress bar that fills from 0% to 100% in 3 seconds.

## How it works
- Two divs: `.progress-container` is the track and `.progress-bar` inside it is the fill.
- `@keyframes animate_progress` starts at `width: 0%` and ends at `width: 100%`.
- `animation: animate_progress 3s;` runs those keyframes once, over 3 seconds.
- `height: 100%` makes the bar as tall as the track.
- `border-radius: 20px` rounds the ends.
- `position: relative; left: 4%;` moves the track a little to the right.

## Remember
- The bar stays full after the animation because a `div` is full width by default. If the bar starts with `width: 0`, use `animation: animate_progress 3s forwards;` to keep it full.
- The default speed curve is `ease`: slow, then fast, then slow. Use `linear` for a steady speed.

## To try next
Use `margin: 20px auto;` on the track instead of `left: 4%` to center it exactly.
