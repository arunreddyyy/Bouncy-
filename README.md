# Bounce

A small canvas toy where you tap to drop balls and drag to throw them.

## Description

I made Bounce to play with simple physics in the browser. The screen is one black canvas. Tap anywhere and a ball drops from that spot. Press, drag and let go, and the ball flies the way you dragged. The farther you drag, the faster it goes.

The balls fall, bounce off the walls and hit each other. Each one has a random size and colour. After about 8 seconds a ball fades away, and there can only be 30 on the screen at once.

It uses plain HTML, CSS and JavaScript, so there is nothing to install. It works with a mouse or a finger.

### Screenshots

 <img width="1366" height="768" alt="Screenshot (182)" src="https://github.com/user-attachments/assets/c8f5ac80-e3f1-47cd-96a5-4d999979ed3c" />" 
https://github.com/arunreddyyy/Bouncy-/blob/bbe962f05e3f74e54841b2897d814b8664f5678c/Screenshot%20(183).png
https://github.com/arunreddyyy/Bouncy-/blob/bbe962f05e3f74e54841b2897d814b8664f5678c/Screenshot%20(184).png
<img width="1366" height="768" alt="Screenshot (183)" src="https://github.com/arunreddyyy/Bouncy-/blob/bbe962f05e3f74e54841b2897d814b8664f5678c" />

## Getting Started

### Dependencies

- A modern browser (Chrome, Firefox, Safari or Edge)

### Installing

- Download or clone this repo
- Keep `index.html`, `script.js` and `style.css` in the same folder

```
git clone https://github.com/arunreddyyy/Bouncy-.git
```

### Executing program

- Open `index.html` in your browser
- Tap or click to drop a ball
- Click, drag and let go to throw one

## Help

**The screen is blank.**
That is normal at the start. Tap somewhere to drop a ball.

**My balls keep disappearing.**
That is on purpose. You can change how long they stay with `LIFE` and `FADE` at the top of `script.js`.

**A tap throws the ball instead of dropping it.**
A press that moves less than 12 pixels counts as a tap. Raise that number in the `pointerup` part of `script.js` if it feels too sensitive.

**I want it bouncier or more crowded.**
Change `MAX`, `GRAV` and `BOUNCE` at the top of `script.js`.

## AI Usage

I used AI to help with two parts of `script.js` the `fit()` function and the code that makes the balls hit and bounce off each other.

I wrote the rest myself. The estimated AI share of the project code is about 12%.

## License

This project is licensed under the MIT License - see the LICENSE file for details
