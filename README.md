# falcon-x
falcon-x
# FALCON X

A cricket bowling machine that throws spin and pace, and only releases the ball when the batsman is actually ready.

I'm building this as part of my M.Des product design work. Most affordable bowling machines are fast and dumb: they throw the same thing on a timer. FALCON X is my attempt at something closer to a real net session, where the machine reads the batsman and can throw any kind of delivery.

## How it works

- **3-wheel launcher.** Controls speed and line.
- **4-wheel spin mechanism.** Two spin motors on the front pipe, with two more added so the machine can produce every spin type at fast-bowling speeds.
- **Telescopic column.** Adjusts release height.
- **ESP32-CAM.** Watches the batsman, adjusts to their position and holds the release until they're ready.

## Status

Prototype stage. Calculations (spin angles per delivery type, safety factors), drawings and prototype testing are being finished before the design goes out for external fabrication.

## Repo layout

```
cad/            SolidWorks models and exports
calculations/   Spin angle values, safety factor studies
firmware/       ESP32-CAM code
docs/           Drawings, test notes, photos
```

## Roadmap

- [ ] Finish calculation study
- [ ] Sign off drawings
- [ ] Prototype testing
- [ ] External fabrication
- [ ] Publish firmware

## About

Built by a final-year M.Des product design student. Feedback and ideas are welcome, just open an issue.
