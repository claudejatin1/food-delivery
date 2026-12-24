# Delivery Dash – Food Rush!

A top-down food delivery arcade game for phones and desktop browsers. Everything is in `index.html`: no build step, server or dependencies.

## Run it

- **Computer:** download `index.html` and double-click it.
- **Phone:** host the file and open its address. GitHub Pages works: Settings > Pages > Deploy from a branch > `main`, `/ (root)`.

## Controls

| Action | Touch | Keyboard |
| --- | --- | --- |
| Ride | Hold the arrow buttons, or swipe the city to cruise | Arrow keys or WASD |
| Brake | Let go, or tap the city when cruising | Let go |
| Pick up / deliver | Round button inside the ring | Space |
| Pause | Pause button | P or Esc |

## Rules

Collect an order at an orange marker, then follow the green line to the customer. Fast drop-offs earn bigger tips, and deliveries in a row build a combo. Crashes cost seconds. Running out of time costs a heart, and losing all three ends the shift.

Coins, upgrades and high scores are saved in the browser with `localStorage`.
