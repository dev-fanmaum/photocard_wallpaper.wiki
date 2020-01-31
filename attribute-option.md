### overlay_border_color

<img src="https://github.com/dev-fanmaum/photocard_wallpaper/blob/Master/wiki/overlay_border_color_capture.png" width="400" height="400">

wallpaper view crop guideline color option 

#### defulat value `#000000(black)`
```
    <com.photocard.wallpaper.WallPaperView
            ...
            app:overlay_border_color="{color}"
            .../>
```

### overlay_device_box_scale

crop view scale size 

#### defulat value `0.9`


|<img src="https://github.com/dev-fanmaum/photocard_wallpaper/blob/Master/wiki/overlay_device_box_scale_dot5_capture.png" width="400" height="400">|
<img src="https://github.com/dev-fanmaum/photocard_wallpaper/blob/Master/wiki/overlay_device_box_scale_dot9_capture.png" width="400" height="400">|
|--|--|
|scale 0.5|scale 0.9|

```
    <com.photocard.wallpaper.WallPaperView
            ...
            app:overlay_device_box_scale="{float}"
            .../>
```

### overlay_border_stock_width

#### defulat value `1dp`


|<img src="https://github.com/dev-fanmaum/photocard_wallpaper/blob/Master/wiki/overlay_border_stock_width_1dp.png" width="400" height="400">|
<img src="https://github.com/dev-fanmaum/photocard_wallpaper/blob/Master/wiki/overlay_border_stock_width_5dp.png" width="400" height="400">|
|--|--|
|width 1dp|width 5dp|

```
    <com.photocard.wallpaper.WallPaperView
            ...
            app:overlay_border_stock_width="{dimension}"
            .../>
```

### overlay_outer_color

#### default `#50000000`

```
    <com.photocard.wallpaper.WallPaperView
            ...
            app:overlay_outer_color="{color}"
            .../>
```

### overlay_inner_drawable

#### default `null`

```
    <com.photocard.wallpaper.WallPaperView
            ...
            app:overlay_inner_drawable="{drawable}"
            .../>
```

you can't `wallpaper_crop_base` drawable
this is a provider lib support drawable file

<img src="https://github.com/dev-fanmaum/photocard_wallpaper/blob/Master/wiki/wall_paper_inner_crop_bsae_example.png" width="400" height="400">

### overlay_inner_drawable_alpha

#### Range : `0 ~ 255`
#### defulat `150`

inner drawable alpha setting 

|<img src="https://github.com/dev-fanmaum/photocard_wallpaper/blob/Master/wiki/inner_drawable_alpha_100.png" width="400" height="400">|
<img src="https://github.com/dev-fanmaum/photocard_wallpaper/blob/Master/wiki/inner_drawable_alpha_255.png" width="400" height="400">|
|--|--|
|alpha 100|alpha 255|

```
    <com.photocard.wallpaper.WallPaperView
            ...
            app:overlay_inner_drawable_alpha="{integer(0~255)}"
            .../>
```