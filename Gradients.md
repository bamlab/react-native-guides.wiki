## Linear gradients in standard shapes

You can easily include gradients in standard shapes (rectangles, triangles, circles and most shapes provided [here](http://browniefed.com/blog/the-shapes-of-react-native/)) using [react-native-linear-gradient](https://github.com/brentvatne/react-native-linear-gradient) with various gradient directions (vertical, horizontal, custom) and several colors.

## Radial gradients in standard shapes

We haven't tried it out but it supposedly works with [this library](https://github.com/magicismight/react-native-svg).

* Recommendation : Take a reco POC and update this document.

* [Gradient Button Example](https://github.com/bamlab/tripica/blob/10e208428426c4d407a55ce342a58721b69b1646/src/components/common/GradientButton.js)
* [Filled Circle Example](https://github.com/bamlab/tripica/blob/fe5c0e2eee74aa99e30c0c7555f1277b2eee47d9/src/components/dashboard/UsageDoughnut/FilledDoughnut.js)

## In graphs

There is no currently no easy way to include gradients in filled graphs, except by using a web view and a web library such as HighChart.

* Recommendation : Challenge the UI

## In Donuts and other non filled shapes

There is no currently no easy way to include gradients in non filled shapes such as donuts, except by using a web view and a web library such as HighChart.

* Recommendation : Challenge the UI

## In texts

Although we haven't tested it, this [library](https://github.com/MattFoley/react-native-fancy-label) seems to provide such a feature.

* Recommendation : Challenge the UI because it looks awful, if the PO insists, take a reco POC user story

