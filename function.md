### inside image setting 
#### `WallpaperView` inner function `getWallPaperImageView()`

if you use to glide 
example
```
        Glide.with({Activity})
            .load({ImageUrl})
            .into({WallPapgerView}.getWallPaperImageView())
```

### Crop Image Setting to WallPaper

#### `WallpaperView` inner function `saveAndCutBitmap({WallPaperCallBack})`

this is WallPaperCallBack Interface

```
interface WallPaperCallBack {

    fun error(e: Throwable)
    fun complete()
}
```

you can't get response `error` and `complete` 

