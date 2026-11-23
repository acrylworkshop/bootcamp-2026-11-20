# ACRYL Bootcamp - 20 November 2026

A hands-on day with ACRYL: build your own app with an agent inside, write a plugin for it while it runs, and share it.

- Event: <https://luma.com/nvede5nv>
- Workshop panel: <https://acryl.dev/workshoppanel>
- Community registry: <https://github.com/acryldev/workshop-2026-11-20>
- Guide: [guide/README.md](guide/README.md)

## The day

From an empty folder to an app that opens in ACRYL's own IDE: projects on the left, the app's page in the middle, files, changes and terminals on the right, a chat model that works on the app beside it, and Claude, Codex or Pi running in terminal tabs in the same folder.

| Block | What you get |
| :--- | :--- |
| 0. Before you start | a checked machine, one model key, a folder |
| 1. Create the app, open the frame | the app running and shown inside the ACRYL frame |
| 2. Your first change | the app's page in the frame showing your edit |
| 3. Connect your model | a chat that answers |
| 4. Chat: your model builds a page | a board page the model wrote, at /app/board |
| 5. A coding agent in a terminal tab | Claude, Codex or Pi working in the app's folder |
| 6. Upgrade an older app onto the frame | an app from before today, opened by the frame |
| 7. Publish it as a starter | the app listed in the workshop registry |

The complete walkthrough, with the commands and the checks: [guide/README.md](guide/README.md).

## Results

One repository per participant who shared an app. Each is credited to its author in the repository description and README.

| Participant | Result | What it is |
| :--- | :--- | :--- |
| Axel Kalinowski | [Hospital Autopilot](https://github.com/acrylworkshop/axel-kalinowski-hospital-autopilot) | Hospital resource planning (HRP) between 24 departments, with a load simulation. |
| Juan Diaz | [3D Objects Camera Projections](https://github.com/acrylworkshop/juan-diaz-3d-camera-projections) | Geometric solids in a three.js space, camera projection onto their faces, and a Flat state that unfolds the selected solid. |
| Vitalii Kuzminov | [Open City](https://github.com/acrylworkshop/vitalii-kuzminov-opencity) | His community instance of Open City, a cel-shaded 3D open-world game in a 1986 city. |
| Brucey (Yi Yu Bruce Liu) | [WeirdnessTracker](https://github.com/acrylworkshop/bruce-liu-weirdnesstracker) | The camera scores how weird your face looks, learns whose face it is and keeps a history. |
| Anthony M. Pesendorfer | [Bubbles](https://github.com/acrylworkshop/anthony-pesendorfer-bubbles) | A local canvas where every bubble is a note or a shell command, and Run walks them in the order you drew. |
| Andreas Petersson | [ACRYL ADE](https://github.com/acrylworkshop/andreas-petersson-ade) | His community instance of ACRYL's Agent Development Environment, from the `acryl.ade` Blueprint. |

## Run a result

Every repository's README has its own commands. They are all ACRYL Blends apps, so the shape is the same, with Node.js 22.19 or newer:

```sh
npm install
npm run dev
```

`npm run dev` opens the app inside the ACRYL frame and prints its address. `npm start` runs the app on its own, without the frame.

## Links

- [ACRYL](https://acryl.dev)
- [ACRYL Blends](https://acrylblends.github.io)
- [Events and earlier materials](https://github.com/acrylworkshop/events)
- [Community registry of workshop apps](https://github.com/acryldev/workshop-2026-11-20)
