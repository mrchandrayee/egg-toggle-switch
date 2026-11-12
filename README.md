# Egg Toggle Switch — HTML & CSS

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/egg-toggle-switch/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A runnable reconstruction of the uploaded 8.4-second video.

## Video analysis
The demo title is “Egg Toggle Switch Using HTML & CSS”. The switch starts with a soft-boiled egg-shaped cream knob on the left. When toggled, it animates to the right and transforms into a fried egg with a white and yellow yolk; a small spoon accent appears. The code panels visibly show the `@-webkit-keyframes flipper` and `@keyframes flipper` animation declarations.

The readable keyframe values shown in the video include:
- 30%: `translateX(-4px)`
- 40%: `translateX(-16px)`
- 50%: `translateX(-24px)`
- 60%: `translateX(-32px)`
- 70%: `translateX(14px)`
- 85%, 100%: `translateX(60px)`
- 15%, 80%: `opacity: 1`
- 95%, 100%: `opacity: 0`

## Features
- Clickable and keyboard-accessible egg toggle.
- Soft-boiled egg changes into a sunny-side-up egg.
- Animated egg white, yolk, shell and spoon detail.
- Dark creator-demo layout with CSS code panels.
- Like, Save and Share demo controls.
- Responsive layout and reduced-motion support.
- No dependencies or build step required.

## Run

```bash
python -m http.server 8000
```

Open http://localhost:8000

## Structure

```text
egg-toggle-switch/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Fidelity note
The recording shows a low-resolution CSS code preview rather than a full source listing. The legible `flipper` keyframe values are preserved in the code preview and README; the egg-to-fried-egg interaction is a functional recreation of the visible animation, not the original creator's exact source.
