# Hava Sheli: notes for whoever continues the code

Children's farm game in Hebrew (RTL), ages 5-9, for desktop and tablet first, phone second. One readable file, `index.html`: CSS, HTML and one plain script. three.js r128 is the only library. Models, thumbnails, music and sounds are all made in code.

## Ground rules from the owner
- No friends, invitations, chat, ads or real money. Nothing withers and the player cannot lose.
- Prices, unlock levels and growing speed are changed in the parents' corner (`S.cfg`, `S.speed`).
- Saved farms must keep loading. New fields need a default. Keep `v:1`, the localStorage keys and the item ids.

- Talk to the owner in Hebrew. Texts in the game are short, in plural and without gendered address where possible.

## Decisions so far
- Harvest and gifts go to the barn, not straight to coins. Sold there, delivered at the stall, or cooked.
- A meal halves the time left until an animal's gift, and a drink halves it again. The favourite food gives 2 gifts. An animal that was not fed is never punished.
- A trough holds 10 meals. The farmer fills only half, and only when it is empty, so that children have a reason to feed the animals.
- The tractor works only on existing plots when the marked area has any. It makes new plots only when the area is all grass.
- The tractor also picks ripe fruit trees in the marked area. A tap on the working tractor stops it (`stopTractor`).
- Trees are `k:'tree'` in `CAT`. With `g` they give that fruit (`isF`), without it they are decoration.
- Fences have a direction (`r`), join at right angles, and closed pens truly hold the animals.
- Learning mode is one click on and one click off. Two levels: 5-6 and 7-9 (`S.lv`).
- Night and rain can always be sent away with one button.
- A right click without dragging lets go of the current choice. With dragging it moves the map.
- A sandbox farm (`S.sb`) has endless coins, everything unlocked, and shortcuts for tests.

## Still open
- Watch a child play for 15 minutes without explanations, and fix what is unclear.
- Try it on a real tablet, and listen to the sounds and to the Hebrew reading voice.
- Facts checked against sources: camel, apple, strawberry, donkey, dog, sheep, vitamin A. The other cards are not checked yet.
- Outside Claude there is no cloud saving. Firebase in the owner's own account was suggested as an option.

## To run it as a Claude artifact
- Load three.js from `https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js` in place of `lib/three.min.js`.
- Declare the capabilities `db`, `user`, `downloads` and `tts`, each as `{}`. Without them the game still runs and saves in the browser only.
- Cloud documents, private to each player: `data/users/<id>/index`, `farm`, `farm-<farmId>`, `backup`, `backup-<farmId>`.

## Map of the script, in order
| Part | Names |
| --- | --- |
| Catalog, goods, recipes | `CAT`, `GN`, `RC`, `V(id, field)` reads a price with the parents' changes |
| State | `S`, `fresh()`, `index()`, `dims()`, `foot()` |
| Saving, several farms, backup check | `save`, `push`, `watch`, `openFarm`, `newFarm`, `clean` (add every new saved field here) |
| Models | `model(parts)`, `G`, `HM` (houses), `lowG` (far-away versions) |
| Animals and people | `SP` (shape of each species), `sculpt`, `makeAnimal` |
| Learning cards | `INFO` |
| Seasons, day, night, rain | `skyS`, `season`, `isNight`, `isRain`, `moveSky` |
| Drawing many things | `Pool`, `live`, `wild`, `drawItems` |
| Rules | `apply`, `harvest`, `collect`, `drive`, `work`, `GOALS`, `quest`, `tally` |
| Farmer | `F`, `farmerTo`, `chore`, `finish`, `moveFarmer` |
| Babies, names, riding | `born`, `grow1`, `rideOn`, `rideStep`, `selBar` |
| Animals moving | `pass`, `clear`, `route`, `moveAnimals` |
| Camera and touch | `setCam`, `pick`, `tap`, the pointer handlers |
| Fences | `strip`, `layFence`, `joins` |
| Windows | `dlg`, `shop`, `market`, `mathGame`, `wordPlay`, `learn`, `myFarms`, `sandbox`, `parents` |

`window.farm` exposes helpers for tests. `farm.sim(n)` runs n steps of 0.05 seconds without drawing.

To add an animal: a line in `CAT` (k `animal`), a shape in `SP`, a gift model in `G` and its name in `GN`, a sound in `sfx`, a name in `BABY`, a card in `INFO`, and the foods it eats in `CAT` (k `food`).

## Added in version 15
- `VERSION` is shown at the bottom of the farms window. Raise it with every update.
- Births: `S.br = {m: off|slow|mid|fast, max}`, `S.bt` last birth. `myHerd()` is the window for births and selling; `sellP(a)` is the price.
- Tractor: `T.on` is null, `drive` (player steers) or `home` (goes back to the garage, or to `S.tp`). See `home()`, `goHome()`, `cruise()`.
- Gates: `gateTo()` moves a gate along its fence; `prot` picks the side of the gate in a new pen (`SIDE`).
- Shades (`over: 1` in CAT) are not in `grid` but in `roofs`; animals rest under them (`h.rest`).
- Playground: CAT `k: 'play'`, moving parts in `PARTS`, children in `kids` / `moveKids`, poses in `kidPose`. At most 8 children, none at night or in rain.
- Farm by the sea: `S.map = 'sea'`. Parcels with z -1 are sand, nothing can be bought behind them. `moveSea`, `drawSea`.
- Every new saved field must also be added to `clean()`.
- Visitors walk on `path` squares: `S.vis` is how many people at once (0-8, 2 when missing), see `moveVis`, `visPet`, `visDlg`.
- Undo: every change goes through `did()` / `placed()`; `undo()` takes back the last one. Removals are kept in `S.un`. `snap()` keeps up to 5 older copies per farm in localStorage (`...-old-<id>`), shown by `oldDlg()`.
- Food stands: CAT `k: 'snack'`, `FOOD`, `toStand()`, `buy()`; `sell` is the income per person.

## Added in version 16
- Fishing: `FISH` (kinds and facts), `FS` (what is happening now), `startFish`, `fishStep`, `pull`, `caught`. Album in `S.fs = {id: [count, longest]}`. The good `fish` is a CAT item with `k: 'catch'`, not sold in the shop.
- Wishes: `S.wi = {id, n, who}`, `newWish`, `moveWish`, `wishDlg`.
- Daily present: `S.gd` day of the last one, `S.gn` how many so far, `present1`, `giftDlg`.
- The player's farmer: `S.ch`, `S.fn` name, `design()`, `makeMe()`, `headParts()`, colours in `PAL`.
- Guests: `S.vis` walkers, `S.km` most children, both in `visDlg()`.

## Added in version 17
- `S.nb` 1 hides every bubble (animals, stalls, troughs, wishes); button `#bubs`.
- Sizes: `SZ` scales each kind (`SP[t].s`); small animals rabbit, guinea, hamster, tortoise, and goat.
- Petting corner: `petsign` marks the pen around it (`zone()`), `petpen` stamps a ready pen (`stampPen`) and is never saved as an item. Children: state `petz`, function `petz()`.
- Helpers: `HELP`, `ROLE`, `S.hp = {id: role}`, `S.fr` 0 = farmer works too, `S.hh` 1 = they may pick and collect. `moveCrew` runs `moveFarmer` with the global `F` pointing at each helper; `ME` is always the farmer.
- Boat: `F.boat`, `sailing`, `sail`, `boatStep`, `boatFish`, `ashore`. Kinds with `at: 'deep'` come only from the boat.

## Added in version 18
- Helicopter: CAT `helipad`. `AIR = {i}` while the farmer runs to the pad (`boardStep`), `F.fly` while he flies (`heliStep`), `flying` widens the camera limits. `landAt(i)` lands on a pad, or beside any square without one. `padI` is the pad where the helicopter stands; it is not saved.
- Crop duster: `dusterDlg`, `duster(w, crop)` with w `seed` or `water`, `PL` is the plane at work, `moveDuster`. The price is 30 (sowing, plus the seeds) or 20 (watering). Seeds are paid bed by bed in `plant()`.
- Through the farmer's eyes: `FP = {yaw, pit, ...}`, `enterFP`, `exitFP`, `fpStep` (walking), `fpCam`, `fpTap`, `fpPick`. `setCam()` hands over to `fpCam()`. `KD(kx, ky)` turns arrow keys into a direction for both views; every vehicle uses it. Building, planting tools and buying land work only from above.
- Camera: `photo()` hides the screen buttons (`body.photo`), `shoot()` takes the picture. Saved through the `downloads` capability in Claude and through a link elsewhere.
