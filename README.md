# Model 801 · Interactive 3D workstation planner

**[Open the interactive 3D planner](https://kestrelworkhq.github.io/model-801-workstation/)**

How much longer does a shared desk become when a team grows from six people to eight? With standard [Kestrelwork Model 801](https://kestrelwork.com/products/model-801-workstation?variant=68793982779701) tops, the answer is **1,401 mm**. The extra pair sits across from each other. Each row gains one 1,397 mm top and one 4 mm joint.

This is a standalone 3D study by [Kestrelwork](https://kestrelwork.com/). Rotate the workstation, switch between Round and Portal legs, compare finishes and change the number of seats. The measurements update as you change the design.

## Run it offline

1. Select **Code → Download ZIP**, then extract the folder.
2. Open [index.html](index.html) in your browser. No build tools, dependencies or account are required.
3. Choose facing seats and compare six with eight. Use the top view to see how the extra pair changes the footprint.

For a room layout, [open the Space Planner](https://kestrelwork.com/pages/design-your-workspace) and place the workstations on your own floor plan. The production 3D configurator is available on the Model 801 product page.

## What the dimensions mean

Each standard top is 55 × 27 inches, or 1,397 × 685.8 mm. Allow 4 mm between adjacent tops. Facing rows share a single 50 mm channel for cables.

| Seats | Tops per row | Row length | Worktop depth across rows |
| ---: | ---: | ---: | ---: |
| 1 | 1 | 1,397 mm | 685.8 mm |
| 2 facing | 1 | 1,397 mm | 1,421.6 mm |
| 4 facing | 2 | 2,798 mm | 1,421.6 mm |
| 6 facing | 3 | 4,199 mm | 1,421.6 mm |
| 8 facing | 4 | 5,600 mm | 1,421.6 mm |

In JavaScript, keep all measurements in millimetres and round only for display.

```js
function footprint(topsPerRow, facing, width = 1397, depth = 685.8) {
  return {
    length: topsPerRow * width + (topsPerRow - 1) * 4,
    depth: facing ? 2 * depth + 50 : depth
  };
}
console.log(footprint(3, true)); // { length: 4199, depth: 1421.6 }
```

## Check the space around the desk

A pair of 600 mm deep chairs placed flush against opposite worktop edges increases the static depth to **2,621.6 mm**. Pull an office chair back, stand up and open the nearest cupboard before judging the clearance. Check the width across the arms of an ergonomic chair as well as the width of the seat.

- [Compare ergonomic office chairs](https://kestrelwork.com/collections/kestrelwork-ergonomic-office-chairs) for different seat heights and arm adjustments.
- Model 801 has a fixed 730 mm surface. For a [standing desk](https://kestrelwork.com/collections/kestrelwork-desks), check the full lift range and cable slack. A height-adjustable desk also needs to reach your seated keyboard height.
- [Check product dimensions](https://kestrelwork.com/pages/compare-products) before ordering.

The demo illustrates nominal worktop geometry. Frame projections, installation allowances, clearances and circulation need a separate check in the actual room. This educational example is independent of the store's production code.
