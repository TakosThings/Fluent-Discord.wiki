## Accent colour
### Accent hue sat and Accent lightness
This option is advanced. Use the [Colour Selector](https://takosthings.github.io/Fluent-Discord/color.html) site.

### Text on accent colour
* **Variable**: `--fluent-text-on-accent-color`
* **Default**: `0, 0, 0`
* **Expected values**: Colour in RGB format.

Changes the colour of text when displayed on top of your accent colour (eg. 'primary buttons'). In most cases you'll want either `0, 0, 0` (black) or `255, 255, 255` (white).

## Acrylic
See [[acrylic]]

### Acrylic background
* **Variable**: `--fluent-acrylic-background`
* **Default**: `url(https://cdn.discordapp.com/attachments/862716886067445820/887579790289297408/Captured_Motion_27.jpg)`
* **Expected value**: Any URL to an image, a colour in HEX, RGB, or HSLA, or a CSS gradient.

Replace the URL with a link to your own image, a solid colour or a CSS gradient.

### Acrylic background blur
* **Variable**: `--fluent-acrylic-background-blur`
* **Default**: `24px`
* **Expected value**: Any number from `1px` to `240px`

Adjusts the blur amount on the acrylic background. Note: Higher values may result in gray fringing around the edges of the background.

### Acrylic background dimness
* **Variable**: `--fluent-acrylic-background-dimness`
* **Default**: `75%`
* **Expected value**: Any number between `0%` and `100%`

Lower values will reveal more of your background. For most images the default value will work well. Decrease this value if your background is darker and you want to see more details.

### Acrylic background saturate
* **Variable**: `--fluent-acrylic-background-saturate`
* **Default**: `140%`
* **Expected value**: Any number above`0%`

There are a range of options here. `0%` is grayscale, `100%` is the 'baseline', anything above `100%` will increase the saturation of the image i.e. colours are boosted.

## Guild icon size
* **Variable**: `--fluent-guilds-icon-size`
* **Default**: `24px`
* **Expected value**: Minimum of `24px`, maximum of `48px`

Adjusts the size of the server icons. The maximum size is `48px`, however values above `30px` will start to overlap the unread messages pills.

---
ℹ The Below options are not available yet, but will be added in a future release
## Guilds
### Guild icon size
* **Variable**: `--fluent-guilds-width`
* **Default**: `48px`
* **Expected value**: Any number from `48px`

Adjusts the width of the server list. The default value is correct to the Fluent design guidelines.  
**Note:** The value should be divisible by 4.

### Guild icon size
* **Variable**: `--fluent-guilds-icon-size`
* **Default**: `calc(var(--fluent-guilds-width) / 2)`
* **Expected value**: At least `24px`, but not higher than the value of `--fluent-guilds-width`

The default `calc()` function will calculate the width of the server list and make the icons _half_ that size. If you want to adjust the icon sizes independently you should remove the default value and specify a size in `px`.  
**Note:** The value should be at least `24px`, and should be divisible by 4.
