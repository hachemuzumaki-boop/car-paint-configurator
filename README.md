# Car paint configurator

Pick a colour and the car is repainted, with a smooth fade. Seven colours are ready, and a round button lets visitors mix their own.

I used this idea on the website of a car body shop. This version has its own drawing of a car, so you can use it as it is or put in your own photos. One HTML file, plain CSS and JavaScript, no library.

![A sports car changing from red to blue, green, yellow and white](preview.gif)

**[Try the live demo](https://hachemuzumaki-boop.github.io/car-paint-configurator/)** · **[Download the ZIP](https://github.com/hachemuzumaki-boop/car-paint-configurator/raw/main/car-paint-configurator.zip)**

## Try it

1. Download the ZIP and unzip it.
2. Double-click `index.html`. It opens in your browser.
3. Click the colour bars, then the round button.

## How it works

The car is an SVG drawing. Its body is filled with one CSS variable, `--paint`. A click changes that variable, and the shadows and reflections stay on top, so any colour looks like paint.

## Change or add a colour

Find the `<button class="paint__chip">` lines. Each one is a colour:

```html
<button class="paint__chip" type="button" style="--c:#c0151d" data-name="Signal red"></button>
```

- `--c` is the colour.
- `data-name` is the name shown under the car.
- To add a colour, copy a line. To remove one, delete it. The "1 of 7" counter updates itself.
- To start on another colour, change `choose(0)` at the end of the script. `0` is the first button, `1` the second.

If you don't want visitors to mix a colour, delete the `<label class="paint__custom">` line.

## Use photos instead of the drawing

You need one photo per colour, all with the same size and the same framing. Only the paint should change.

1. Delete the whole `<svg>` inside `<div class="paint__stage">`.
2. Put your photos there, **in the same order as the colour buttons**:

```html
<img class="paint__photo" src="car-red.webp" alt="Car in signal red">
<img class="paint__photo" src="car-blue.webp" alt="Car in shark blue">
<img class="paint__photo" src="car-green.webp" alt="Car in forest green">
```

3. Keep one button per photo.
4. Delete the `<label class="paint__custom">` line, because a photo can't take any colour.

The script notices the photos and fades between them.

## Use another drawing

Any SVG works: a chair, a shoe, a wall, a bike. Fill the parts that should change with the variable:

```html
<path d="..." style="fill:var(--paint)"/>
```

## Add it to your website

Open `index.html` in a text editor. The three parts are marked with big comments.

1. Copy **1. CONFIGURATOR STYLES** into the `<head>` of your page.
2. Copy `<div class="paint" data-paint-configurator>` and everything in it from **2. CONFIGURATOR HTML** to where you want the car.
3. Copy **3. CONFIGURATOR SCRIPT** just before `</body>`.

The text is white by default, for a dark background. On a light page, change `--paint-text` and `--paint-muted`.

## Change the look

At the top of the styles:

| Setting | What it does | Default |
| --- | --- | --- |
| `--paint-speed` | How long the colour change takes | `.6s` |
| `--paint-text` | Colour of the paint name | `#fff` |
| `--paint-muted` | Colour of the counter | `#9aa0ad` |
| `--paint-focus` | Outline when using the keyboard | `#4d8dff` |

## Change it with an AI assistant

Paste one of these into ChatGPT, Claude or another assistant, replace the words in [brackets], and add the full content of `index.html` below it.

**My colours and my language**

```text
Below is a single HTML file with a car paint configurator.
Replace the colours with these:
- [Midnight blue, #14213d]
- [Copper, #b5622e]
- [Pearl white, #f1efe9]
Start on [Copper]. Translate all visible text and aria-labels to [French], including the "1 of 7" counter in the script.
[Keep / remove] the button that mixes a custom colour.
Don't change how the script works.
Give me the full file, then list what you changed.
```

**Another product**

```text
Below is a single HTML file with a car paint configurator.
Replace the car with [an armchair] drawn as clean inline SVG, seen from [the front].
- Fill only [the fabric] with style="fill:var(--paint)".
- Put shadows and highlights on top as black and white shapes with low opacity, so every colour looks natural.
- Keep [the wooden legs] in a fixed colour.
- Keep the class names, the colour buttons and the script.
Give me the full file, then tell me which shapes change colour.
```

**Make the photos** (for an image tool)

```text
Using the attached photo as reference, change only the paint colour of the car to [deep green, #14613f].
Keep the same car, angle, framing, wheels, windows, lights, reflections, shadows and background. Same image size. No text, no logo.
```

Repeat it from the same original photo for each colour, so small changes don't add up.

**Put it in my site**

```text
Below are two files: a paint configurator demo, and my own page.
Add the configurator to my page [after the services section].
- Copy only the parts marked 1, 2 and 3 in the comments, without the demo page styles.
- Use my fonts, and adapt --paint-text and --paint-muted to my background.
- On phones it must fit the screen with no sideways scrolling.
- Don't change the rest of my page.
Give me my full page back, then list every line you added.
```

## If something is wrong

- **The wrong photo shows.** The photos and the buttons must be in the same order.
- **The picture jumps when the colour changes.** Your photos don't have the same size or framing.
- **The colour changes without a fade.** The browser is old and doesn't know `@property`. Everything else still works.

## Good to know

- The colours are real buttons, so they work with the keyboard and with screen readers.
- If someone's device is set to reduce motion, the colour changes at once.
- Tested in Chrome on Windows, at desktop and phone sizes.
- The demo page loads its font from Google Fonts. The effect works without it.

## Licence

[MIT](LICENSE), drawing included. Use it in personal or client projects.

Made by [Mohamed Hachem Haouami](https://mohamed-hachem.netlify.app/), web designer.
