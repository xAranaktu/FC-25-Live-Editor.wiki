The FC 25 Live Editor allows you to import the miniface for any real or youth player. The minifaces will be visible only when Live Editor will be working, so if you run the game without the tool you won't be able to see the new minifaces.
This feature doesn't work for created player in player career mode and for homegrown talent.

# Table of Contents
- [Game file format](#game-file-format)
- [Converting image](#converting-image)
- [Importing the miniface via Players Editor](#importing-the-miniface-via-players-editor)
  * [Open Player Editor](#open-player-editor)
  * [Importing miniface](#importing-miniface)
- [Errors](#errors)
- [Importing multiple minifaces](#importing-multiple-minifaces)
- [Deleting imported minifaces](#deleting-imported-minifaces)

# Game file format

To avoid any potential errors you should use the same image format and size as the game uses. FC 25 is using [DDS](https://en.wikipedia.org/wiki/DirectDraw_Surface) ([DXT5](https://en.wikipedia.org/wiki/S3_Texture_Compression)) textures, the height and width of image is 180px.

# Converting image
To convert the image manually I'm using [paint.net](https://www.getpaint.net/) which allows you to change format to BC3 (linear, DXT5) while saving the image.

As far as I know there are also Adobe Photoshop plugins and even online converters which can convert images to DXT5 format.

![](https://i.imgur.com/KJYcRSL.png)

If you are a little more advanced user and you want to convert multiple images at once you can use [ImageMagick](https://imagemagick.org/index.php) command line.

For example, png to dds:
```
mogrify -format png *.dds
```

# Importing the miniface via Players Editor

## Open Player Editor

To open player editor:
- Run the FC 25 Live Editor. ([Getting Started Guide](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/Getting-Started))
- Load the game mode where you want to edit player
- Press F9 on your keyboard to open the menu
- From `Features` click on `Players`

![](https://i.imgur.com/99Lz2ew.png)

- Find Player and Click on `Edit` icon to start editing him

![](https://i.imgur.com/wpk0nNt.png)

- You can now edit the player.

## Importing miniface

- When you are in player editor click on `Player` -> `Miniface` -> `Import Miniface`

![](https://i.imgur.com/zefyNt8.png)

- Then find the image on your disk, select it and press `Ok` to confirm

![](https://i.imgur.com/xxaaqru.png)

# Errors

If you get an error or your game keeps crashing when loading minifaces then [Deleting imported minifaces](#deleting-imported-minifaces).

Next, make sure you import the miniface with correct file format and correct size.
The most common error is casued because people isn't resizing their minifaces or they don't convert their images to DDS (they just simply rename png/jpg to dds) or isn't using same dds format as the game. 
If you are one of them then read these again:
- [Game file format](#game-file-format)
- [Converting image](#converting-image)



# Importing multiple minifaces

The Live Editor is loading the minifaces from:
- `C:\FC 25 Live Editor\mods\legacy\data\ui\imgAssets\heads`
- `C:\FC 25 Live Editor\mods\legacy\data\ui\imgAssets\youthheads`

You need to run the live editor at least once to have the `C:\FC 25 Live Editor` folder.

![](https://i.imgur.com/z6uAidP.png)

If you want to import multiple minifaces simply move the files to `C:\FC 25 Live Editor\mods\legacy\data\ui\imgAssets\heads`
For example, if you want to add face for `Ignatius Ganago (ID: 241130)` then put the miniface in `C:\FC 25 Live Editor\mods\legacy\data\ui\imgAssets\heads` and name it `p241130.DDS` if you have visible file extensions in your system (I do have), if not then name it `p241130`.

# Deleting imported minifaces

Delete the images you don't want from:
- `C:\FC 25 Live Editor\mods\legacy\data\ui\imgAssets\heads`
- `C:\FC 25 Live Editor\mods\legacy\data\ui\imgAssets\youthheads`
