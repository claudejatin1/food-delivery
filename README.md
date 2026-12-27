# Delivery Dash – Food Rush!

A 3D food delivery driving game for phones and desktop browsers. Everything is in `index.html`: no build step, server or dependencies. It needs a browser with WebGL 2, such as a current Chrome or Safari.

## Run it

- **Computer:** download `index.html` and double-click it.
- **Phone:** host the file and open its address. GitHub Pages works: Settings > Pages > Deploy from a branch > `main`, `/ (root)`.

## Install it

On the [live page](https://claudejatin1.github.io/food-delivery/), choose **Install app** or **Add to Home screen** in the browser menu. On an iPhone use Share, then *Add to Home Screen*. The game gets its own icon, opens full screen and works offline.

`manifest.webmanifest`, `icons/` and `sw.js` make this work. `sw.js` fetches new files whenever there is a connection, so it needs no change when the game is updated.

## Controls

| Action | Buttons | Swipe on the road | Keyboard |
| --- | --- | --- | --- |
| Accelerate | Gas (up) | Swipe up to lock the gas | Up or W |
| Steer | Left and right | Drag sideways | Left / Right or A / D |
| Brake, then reverse | Brake (down) | Swipe down and hold | Down or S |
| Pick up / deliver | Round button, slowed down inside the ring | | Space |
| Pause | Pause button | | P or Esc |

## Rules

Collect an order at an orange ring, then follow the green arrows to the customer. Fast drop-offs earn bigger tips, and deliveries in a row build a combo. Crashes cost seconds. Running out of time costs a heart, and losing all three ends the shift.

Coins, upgrades and high scores are saved in the browser with `localStorage`.
