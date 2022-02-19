## Accent colour
Variables for the Windows accent colours are available on the [Colour Selector](https://takosthings.github.io/Fluent-Discord/color.html) site.

### Text on accent colour
* **Variable**: `--fluent-text-on-accent-color`
* **Default**: `0, 0, 0`
* **Expected values**: Colour in RGB format.

Changes the colour of text when displayed on top of your accent colour (eg. 'primary buttons'). In most cases you'll want either `0, 0, 0` (black) or `255, 255, 255` (white).

## Acrylic
See [[acrylic]]

### Acrylic background
* **Variable**: `--fluent-acrylic-background`
* **Default**: `url(https://cdn.discordapp.com/attachments/862716886067445820/873634258118397972/blue_teal_purple_gradient.jpg)`
* **Expected value**: Any URL to an image, a colour in HEX, RGB, or HSLA, or a CSS gradient.

Replace the URL with a link to your own image, a solid colour or a CSS gradient.

### Acrylic background blur
* **Variable**: `--fluent-acrylic-background-blur`
* **Default**: `0px`
* **Expected value**: Any number from `1px` to `240px`

Adjusts the blur amount on the acrylic background. You **must** read the warnings on [[acrylic]].

### Acrylic background saturation
* **Variable**: `--fluent-acrylic-background-saturation`
* **Default**: `100%`
* **Expected value**: Any number from `0%`

Increase this number to help boost colours through the background blur if you are using it. `0%` will give you a black and white image. `100%` give you normal colours. Anything above `100%` will increase how vivid or intense colours are.

## Guild icon size
* **Variable**: `--fluent-guilds-icon-size`
* **Default**: `24px`
* **Expected value**: Any number from `1px` to `48px`

Adjusts the size of the server icons. The maximum size is `48px`, however values above `30px` will start to overlap the unread messages pills.

## Chat box GIF button
* **Variable**: `--fluent-chatbox-gif-button-visibility`
* **Default**: `none`
* **Expected value**: `none` or `block`

Changes the visibility of the GIF button in the chat box. This button is hidden by default and can be accessed via the emoji picker.

## Chat box stickers button
* **Variable**: `--fluent-chatbox-stickers-button-visibility`
* **Default**: `none`
* **Expected value**: `none` or `block`

Changes the visibility of the stickers button in the chat box. This button is hidden by default and can be accessed via the emoji picker.