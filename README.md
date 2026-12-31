# Dawn Watch Cub School

A free browser game by GrayRose Creations. Design a lion and four cubs, look after them, train them through three levels and go on patrol to help other animals. `index.html` is the page and `games.js` holds most of the mini games. There is nothing to install or build.

- **Put it online:** Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
- **Saved progress:** kept in each player's own browser. The "Start a new game" button is in the menu that opens from your own lion's name tag.
- **Colors and markings:** `FURS`, `HAIRS`, `EYES` and `MARKS`. Add new ones at the end, because saves remember a color by its place in the list.
- **Training games:** `TRAIN` lists four games for each of the three levels.
- **Patrol missions:** `CALLS`. `t` is the training level that unlocks a mission and `g` lists its mini games in order. Add new missions at the end, because saves remember them by their place in the list. `HOW` holds each patrol game's name and instructions.
- **Mini games:** level 1 training is in `play` in `index.html`. All the others are in `games.js`, with notes at the top.
- **After changing `games.js`:** raise the `?v=` number on its script line in `index.html`, so players' browsers fetch the new file.
- **Care games:** `CARE` and `snack`.
- **Counting:** this game is made for children, so it does not load the hub's `track.js`.
