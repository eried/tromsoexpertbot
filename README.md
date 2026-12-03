# Tromsø Aurora Expert

Is there aurora over Tromsø right now? A bot watches public webcams around the city and answers that question, live at [aurora.ried.no](https://aurora.ried.no) and as alerts on Telegram via [@tromsoexpertbot](https://t.me/tromsoexpertbot).

This repository holds the website and a large archive of labelled night-sky photos. The bot's own detection code is not published, but the idea behind it is simple, and this page explains enough for you to build your own.

## What is here

| Path | What it is |
|------|------------|
| `docs/` | The website served at aurora.ried.no |
| `data/archive/` | Thousands of webcam photos from Tromsø, with and without aurora |
| `data/calibration_images/` | A few full sets of photos taken at the same moment from every camera |

### Reading the photo names

```
20261021-190502-UiT_East_013.jpg
└──date─┘ └time┘ └camera─┘ └score
```

Date and time are UTC. The last number is the score the bot gave that photo at the time: `000` means it saw nothing, higher means more aurora. The scores are not perfect, which is the point: they make the archive a ready-made test set for your own detector.

## How to build your own

### 1. Find cameras

Public webcams that point at the sky are enough. Weather services, universities, ski lifts and harbours often publish a still image that refreshes every few minutes. Several cameras looking in different directions are far better than one.

### 2. Only look at the sky

Mark the part of each image that is sky and ignore the rest. Street lights, windows, ships and snow lit by the city all sit below the horizon and will fool any detector that looks at the whole frame.

### 3. Look for the colour

Aurora is mostly green, sometimes with red or violet. Convert the image from RGB to a colour space that separates colour from brightness (HSV is the usual choice), and count the sky pixels whose colour and brightness fall in the range you expect. The share of matching pixels is your raw score.

### 4. Throw away the noise

This is where most of the work goes.

- **Sensor noise**: dark images are full of isolated coloured specks. Aurora comes in patches, so keep connected groups of pixels and drop the lone ones.
- **Each camera is different**: some have a green tint at night, some a wide lens where aurora covers a small part of the frame. Measure what each camera reports on nights with no aurora and judge it against that, not against a single global number.
- **City light on clouds**: low cloud lit from below can look greenish. Checking the weather forecast for cloud cover helps you tell "nothing there" from "can't see".
- **The moon and twilight**: bright skies wash everything out. Only run detection when the sun is well below the horizon.

### 5. Ask for agreement

One camera can be wrong. Two cameras seeing it at the same moment is strong evidence. Let a single camera trigger an alert only when its reading is very strong.

### 6. Do not spam

Aurora flickers. Once you have alerted, wait before alerting again, and wait less if it is getting stronger. Keep showing "yes" for a while after the cameras lose it, because people look a few minutes after the alert.

### 7. Tune against real photos

Rate a few dozen photos by eye, run your detector over them, and adjust until its ranking agrees with yours. Then try it on nights it has not seen. The archive in `data/archive/` is there for exactly this.

## When the bot watches

Tromsø is at 69.65° N, so the calendar matters as much as the clock.

| Period | Behaviour |
|--------|-----------|
| Late November to late January | Polar night: watching around the clock |
| Autumn and spring | Watching from dusk to dawn |
| Late April to mid August | Midnight sun: nothing to see, the bot sleeps |

## Photos

The photos come from public webcams and are kept here for research and tinkering. The camera owners keep the rights to their images.
