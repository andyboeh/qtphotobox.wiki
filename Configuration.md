# Configuration

QtPhotobox is configured in a file called "settings.ini" which can be found in a subfolder in the user's home directory: `~/.qtphotobox/settings.ini`. This file can be fully configured using the GUI. However, some of the settings, especially the picture modification options, need explanation.

## Picture Processing

The concept is that QtPhotobox takes one or several pictures and applies filters on it. The following filters are available:

  * move
  * scale
  * grayscale
  * copy
  * rotate
  * crop

All settings need to be specified in one single string, the filter string. The individual commands are separated by a comma, the options to the commands are separated by a colon and they usually consist of key-value pairs.

## Examples

Consider the following example: `scale:width=1890:height=1260,move:top=434:left=236,copy,grayscale,scale:width=400,move:top=800:left=0`

This assembles the picture twice, the first one is scaled to 1890x1260 pixels and placed at 434,236. Then, a copy (of the unmodified image!) is generated, converted to grayscale, scaled to 400x* pixels and moved to 800,0.

If you specify `copy`, the original, unmodified image is copied and new filters can be applied to the copy. This is needed to be able to place the same picture several times into the resulting image.