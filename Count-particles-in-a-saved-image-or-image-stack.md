These instructions assume you have basic familiarity with ImageJ.

## Spandex Stack
*Use it for:* counting particles in a z-stack.
1. Open your z-stack with ImageJ, and run the plugin. If you have more than one image open, the plugin will run on the top-most image window.
2. Choose your settings. If you are not sure, I suggest using the 'show intermediate images' mode, to get more insight. Especially check out the NIR (normalized intensity range) image if you're fine-tuning your settings. You'll probably want to re-scale the NIR image histogram using ImageJ's histogram tool, so you can see what you're doing.
    - Sigma (decrease for small particles): This filter adjusts the size of the particles in the image. If your particles look blurry in the NIR image, try making it smaller.
    - Particle threshold: This filter is a 'cutoff' for particle brightness. Particles brighter than this value will all be counted - dimmer particles will be ignored. If the particle counting results don't look like what you'd expect, compare the NIR image with the thresholded (black and white) image. You can also move your cursor over one of your particles in the NIR image to see how bright it is, and compare that to the background value.
    - Bare silicon threshold: This threshold is used to remove very large bright features in the image, like bare silicon regions and/or contaminating salt or dust. It's still under development.

## Spandex Flicker
*Use it for:* counting nanorods in a time series of images, where nanorods flicker from bright to dark as they spin around. It's operationally identical to _Spandex Stack_, so follow the same instructions for adjusting your thresholds.

## Spandex Single
*Use it for:* counting particles in a single image frame. It's also operationally almost identical to the other plugins.