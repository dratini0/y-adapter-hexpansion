# Y-adapter hexpansion

Ever felt like, that while hexagons are [widely known to be the bestagons](https://www.youtube.com/watch?v=thOifuHs6eY), 6 sides on a badge is just not enough for all of your addons?
Never fear, the Y adapter is here, allowing you to plug two hexpansions into one connector on your badge!
(Note: might not actually be shaped like a Y. And probably violates the hexpansion standard in multiple ways.)

The main connector passes all signals through, while the auxiliary connector only supplies power, as well as physical mounting.
For some hexpansions, that will be enough.
If not, there is some solder jumpers for you to reroute the I2C and detect pins - but keep in mind that might cause I2C address conflicts!

Additionally, keep in mind that wide hexpansions might overlap if inserted into the Y adapter - there are only 360° around a circle, and I can't change that!

## Acknowledgements

Uses the [hexpansion template from EMF](https://github.com/emfcamp/badge-2024-hardware/tree/main/hexpansion)
