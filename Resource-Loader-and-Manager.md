The resource loader and manager is a very important part of the framework, as it bring at lot great things.

The static class `ge.Res` acts as a resource loader and manager.


### Loading resources

Before using any resource, you need to load them. To do so, simply call `ge.Res.load()` once at
the start of the `game.py` file.

The resource loader will look into your `assets` folder and sub-folders and load any resource 
it finds (currently loaded : png, jpg, bmp, ttf, tmx)

If you want to check which resources were loaded, you can call `ge.Res.print_tree()` which will
print a representation of your asset folder and sub-folders with all the resources it loaded.

For example :  
[[img/res_tree.png]]

~~If you want to have a custom name for your resource folder, you can change the value of `ge.RES_DIR`.~~
(not supported yet)<br>
The loader will look into the folder specified by this constant. By default `ge.RES_DIR = "assets"`.


### Using resources

After loading, you can access a specific resource this way : `ge.Res.path_to.my_res.filename`.

For example, to get the _snake_ Texture from previous example : `ge.Res.gfx.monsters.snake`;
to get the _level_ TiledMap : `ge.Res.maps.level`.

The way you access your resources depends on how you organize them in your `assets` folder.

The resource manager also provides shortcuts to access a specific type of resource directly 
without typing the whole path.
 - `ge.Res.Textures` to access textures (e.g. `ge.Res.Textures.snake`)
 - `ge.Res.Fonts` to access fonts (e.g. `ge.Res.Fonts.arial`)
 - `ge.Res.Maps` to access tmx maps (e.g. `ge.Res.Maps.level`)
 
You can also iterate over Res or any of its shortcuts above. They behave like a dictionary.

For example : 
```python
import src.sfmlGameEngine as ge
ge.Res.load()

# printing names of files and folders found at the root of 'assets'
for name in ge.Res:
    print(name)

# printing all textures filenames and sizes found in 'assets' folder and sub-folders
for name, resource in ge.Res.Textures.items():
    print(name, resource.size)
```

To use the resource manager efficiently, there are some naming rules to follow for your assets:
 1. All your files and folders names should follow variable naming rules (no special characters 
 other than underscore '_' , name should not start with a number, no spaces)
 2. None of your files or folders names should start with an underscore
 3. The names `Textures`, `Maps` and `Fonts` are reserved (although 
 you can use `textures`,`maps` and `fonts`)
 
 <br>
 
 ***
<- [[Window and Game loop]] | [[Scenes, Layers and Camera]] ->