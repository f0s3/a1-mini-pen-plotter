# A1 mini Pen Plotter

Turn a Bambu Lab A1 mini into a pen plotter. This app turns pictures and text into files the printer can draw with a real pen.

It is **one HTML file**. There is nothing to install, it works without internet, and your pictures never leave your computer.

![The A1 mini drawing a blueprint with a ballpoint pen](images/demo.gif)

## What you need

- A **Bambu Lab A1 mini**. The files are made for this printer only.
- The [**3D printed pen holder** from MakerWorld](https://makerworld.com/en/models/3963617) this app was made for. The app relies on its exact pen position.
- [Bambu Studio](https://bambulab.com/en/download/studio)
- A pen 6 to 12 mm thick, paper, tape and a thin piece of card (about 0.2 mm, a bit thicker than a sheet of paper)

## Get the app

1. Press **Code → Download ZIP** at the top of this page and unzip it.
2. Open `index.html` in your browser. It has been tested in Chrome on Windows.

## Make a drawing

![The app with a blueprint loaded](images/picture.png)

1. Stay on the **Picture** tab and press **Open a picture**. SVG drawings work best. Photos and other images work too.
2. Under **Turn it into lines**, choose how it is drawn: follow the SVG's lines, outlines, straight shading, wavy shading or one big spiral. Contrast and brightness decide how much gets drawn.
3. Set the size, angle and place. The biggest drawing is 160 × 150 mm. For something larger, split it over several sheets.
4. Choose the **Drawing area** that matches your paper.
5. Under **Filament loaded in your printer**, choose a type you have loaded: PLA, PETG, PLA-CF, PETG-CF or TPU. No filament is used, but Bambu Studio only sends the file if the type matches.
6. Press **Save printer file**. You get a `.gcode.3mf` file.

There is an example in [`examples`](examples).

**More than one color:** press **Add a color**, then use **Cut out a piece** or **Pick a line** to choose what is drawn with it. The printer stops so you can change pens. *Color changes have been checked in software but not yet on a real printer, so stay close the first time.*

## Write with handwriting

![The Handwriting tab](images/handwriting.png)

1. Open the **Handwriting** tab and type or paste your text. Long text continues on more pages.
2. Pick a style. Three pen styles are built in, and handwriting fonts already on your computer are listed too.
3. Adjust the size, lean, spacing and natural variation. **Write it again** gives a slightly different version.

### Use your own handwriting

![Making a style from a photo of a letter sheet](images/own-style.jpg)

Press **Make a style from your handwriting**, then either:

- **Fill in a sheet (best result).** Print the letter sheet or let the plotter draw it, write one letter in each box, and open a photo of it.
- **Use any photo.** The app puts a box around each letter and you type what it is.

Click a badly read letter to leave it out, then press **Save and use it**. Styles are remembered in that browser. **Save as a file** lets you back one up or share it.

## Draw it on the printer

> **Take the pen cover off before you start.** The printer touches the plate with its nozzle first. A pen sticks out below the nozzle and would hit the plate.

1. Tape the paper flat on the plate, where the app shows the drawing area.
2. Open the saved file in Bambu Studio. **Don't slice it again.**
3. Press **Print plate**. Choose a filament of the type you picked in the app. No filament is used and nothing is heated.
4. Turn **off** Auto Bed Leveling, Flow Dynamics Calibration and Timelapse, then send it. Keep the printer's speed on Standard.
5. The printer homes, moves over the paper and waits there for 30 seconds, with the nozzle 10 mm above it. During that time:
   - snap the pen cover on
   - put the thin card under the pen
   - lower the pen until it touches the card, and tighten the ring
   - take the card away
6. The head lifts, waits a few seconds, and starts drawing.

Stay beside the printer while it draws. Take the pen cover off before you print or home again.

## If something isn't right

| Problem | Try this |
|---|---|
| The pen doesn't touch the paper | Use a thinner card, or raise **Press after touching** a little under **Pen and speed** |
| The pen presses too hard or tears the paper | Use a slightly thicker card, or lower **Press after touching** |
| 30 seconds is too short | Raise **Time to set the pen** under **Pen and speed** |
| Bambu Studio won't let you print | In the app, choose a filament type you have loaded and save the file again. Don't sync the filament list |
| Small details are missing | Lower **Skip lines shorter than** |
| The drawing is in the wrong place | Check that the paper covers the drawing area shown in the app |

## If you like this project

The app and the printed parts are free, and I plan to keep improving them. If they saved you from buying a plotter, you can buy me a coffee. Every bit helps me spend more time on projects like this one. Thank you!

**[☕ Support me on Ko-fi](https://ko-fi.com/f0s30n3)**

You can also give the [model on MakerWorld](https://makerworld.com/en/models/3963617) a boost, or star this page.

## Good to know

This is a hobby project, not made or approved by Bambu Lab. Use it at your own risk.
