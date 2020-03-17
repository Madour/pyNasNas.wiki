The resource loader and manager is a very important part of the framework, as it bring at lot great things.

The static class `ge.Res` acts as a resource loader and manager.


### Loading resources

Before using any resource, you need to load them. To do so, simply call `ge.Res.load()`.

The resource loader will look into your `assets` folder and sub-folders and load any resource 
it finds (currently loaded : png, jpg, bmp, ttf, tmx)

If you want to check which resources were loaded, you can call `ge.Res.print_tree()` which will
print a representation of your asset folder and sub-folders with all the resources it loaded.

For example :  
[[img/res_tree.png]]

If you want to have a custom name for your resource folder, you can change the value of `ge.RES_DIR`.
The loader will look into the folder specified by this constant. By default `ge.RES_DIR = "assets"`.
