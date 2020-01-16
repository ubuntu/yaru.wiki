WIP:

1) Do not touch _common.scss after sync except the rounding and padding metrics in at the top (we are slimmer and less round)
2) Try to avoid changes to _drawing.scss - if not really necessary just do not change it at all, because it can affect dozens of places in _common.scss 
3) Play with the following colors only in _color.scss as the rest descents from those accordingly:
```
$base_color: if($variant == 'light', #ffffff, lighten(desaturate($jet, 20%), 11%));
$text_color: if($variant == 'light', black, white);
$bg_color: if($variant == 'light', $porcelain, lighten($inkstone, 0.5%));
$fg_color: if($variant == 'light', $inkstone, $porcelain);

$selected_fg_color: #ffffff;
$selected_bg_color: if($variant == 'light', $orange, darken($orange, 4%));
```
For widgets like suggested action buttons, switches, sliders and the headerbar we have direct widgets colors:
``` 
//special cased widget colors
$suggested_bg_color: if($variant == 'light', lighten($green, 5%), darken($green, 5%));
$suggested_border_color: if($variant=='light', darken($suggested_bg_color, 5%), darken($suggested_bg_color, 10%));
$progress_bg_color: if($variant=='light', $aubergine, darken($aubergine, 8%));
$progress_border_color: if($variant=='light', $aubergine, darken($aubergine, 8%));
$checkradio_bg_color: if($variant=='light', $aubergine, darken($aubergine, 8%));
$checkradio_fg_color: #ffffff;
$switch_bg_color: if($variant=='light', $aubergine, darken($aubergine, 8%));
$switch_border_color: if($variant=='light', darken($aubergine, 15%), darken($borders_color, 5%));
$focus_border_color: lighten($aubergine, 14%);
// Headerbar bg colors for the "mixed" theme
$headerbar_bg_color: #323030;
$headerbar_fg_color: $porcelain;
...
``` 

The upstream theme is so "smart" that it changes the whole theme according to the 4 colors at the top. This is a big benefit of using the upstream theme as our start and this should be really taken as a big advantage over having our own build (not talking about meson here)