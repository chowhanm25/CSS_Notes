# Practice Set 1: CSS basics

Revision notes by Munna Chowhan

## What is practised
- Text color with `color`
- Three ways to add CSS: inline (`style="..."`), style tag (`<style>`), external file (`index.css`)
- Selectors: element (`p`), id (`#heading`), class (`.special_heading`), group (`#first, #second`)
- Comments: `/* ... */` in CSS

## Which color wins?
`#heading` gets a color from all three places.

1. Inline: `gold`. This one wins.
2. Style tag: `blueviolet`. Shows if the inline style is removed.
3. External file: `lightslategray`. Shows only if both above are removed.

The style tag beats the external file here because it comes after the `<link>` tag. When two selectors are equally strong, the later rule wins.
