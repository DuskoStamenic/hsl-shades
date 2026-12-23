# HSL shades

Pick one color, get a family of shades that belong together.

**[Try it live](https://duskostamenic.github.io/hsl-shades/)**

Choosing a color is easy. Finding the darker one for a hover state, the lighter one for a background, and the few in between is where it gets fiddly. HSL shades does that part: move three sliders until the color feels right, and the lighter and darker versions follow along.

## What you can do

- **Shape a color** with the hue, saturation and lightness sliders.
- **See its shades** side by side, from dark to light. Start with 5 and add up to 12.
- **Copy a hex code** by clicking a box, then paste it into Figma, your CSS or anywhere else.

It suits designers starting a palette, developers who need a quick hover color, and anyone curious about how HSL works. Because only lightness changes from box to box, you can see what that one number does to a color.

## Good to know

Each box is a fixed step away from your base color, such as `l + 10` or `l - 20`. If the base is already very light or very dark, the boxes at that end reach pure white or black.

## Under the hood

The whole app is one HTML file: no frameworks, no build step, nothing to install. Download `index.html` and open it in a browser, and it works offline too. To change the steps between shades, edit the `STEPS` list in the script.

It began as a small CodePen experiment with CSS relative colors.
