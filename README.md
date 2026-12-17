# Aurora Rays

animated wallpaper: a glowing aurora with fine light rays, softly falling snow and twinkling stars over a winter night sky

![Aurora Rays](preview.jpg)

## Use

Open the page and press **F** (or double-click) for fullscreen.

| Key | Action |
| --- | --- |
| F | Fullscreen |
| H | Show/Hide Controls |
| Space | Pause |

The control panel hides by itself after a few seconds without mouse movement.

Every start creates a new sky: a new direction and shape for the aurora and a new star field.

## Settings

**Aurora**

- **Aurora Detail:** render quality from 1 to 5; lower it if your graphics card struggles
- **Aurora Brightness, Aurora Speed**
- **Aurora Rays:** the broad, soft structure of the light curtains
- **Aurora Streaks:** how strongly the fine vertical rays show
- **Streak Fineness:** from a few broad rays to many thin ones
- **Streak Length:** how far the rays stretch upwards
- **Multicolor Strength:** intensity of the green to blue to violet gradient
- **Multicolor Chance:** how often the gradient appears, from never (0) to always (100); it fades in and out every few minutes

**Snow**

- **Snow Amount, Flake Size, Flake Blur, Flake Brightness**
- **Fall Speed, Sideways Drift**

**Stars and Image**

- **Stars Amount, Stars Brightness, Stars Twinkle**
- **Grain, Grain Size:** film grain
- **Vignette:** strength of the darkened edges

**Colors**

- **Aurora Color, Upper Color:** the lower and upper part of the aurora
- **Multi Middle, Multi Top:** the middle and top of the multicolor gradient
- **Sky Color, Vignette Color**

**Buttons**

- **New Sky:** new random aurora and stars
- **Default:** resets everything

Settings are remembered in your browser.

Everything is in a single `index.html` with no dependencies, so it also works offline when opened directly from disk. It needs WebGL 2, which every current browser supports.
