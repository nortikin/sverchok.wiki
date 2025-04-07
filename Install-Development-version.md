### To install Sverchok the way you can develop it, test, and work with Github. For UNIX-type OS with directory ~/src and ${BLENDER_VERSION}:

```
$ cd src/
$ git clone git@github.com:nortikin/sverchok.git
$ mkdir -p ~/.config/blender/${BLENDER_VERSION}/scripts/addons/
$ ln -s ~/src/sverchok ~/.config/blender/${BLENDER_VERSION}/scripts/addons/
```

### To install Sverchok the way you can develop it, test, and work with Github. For Vindovs OS please, not use C:\\ drive. with D:\\%YOUR_FOLDER% and %BLENDER_VERSION%:
**!!With administrator rights!!**

```
> cmd
> d:
> cd d:\%YOUR_FOLDER%
> git clone git@github.com:nortikin/sverchok.git
> mkdir -p "C:\users\%username%\AppData\Roaming\Blender Foundation\Blender\%BLENDER_VERSION%\scripts\addons\"
> mklink "d:\%YOUR_FOLDER%\sverchok" "C:\users\%username%\AppData\Roaming\Blender Foundation\Blender\%BLENDER_VERSION%\scripts\addons\"
```

After this, go to Blender preferences, locate Sverchok addon and enable it as usual.

Now you can use Sverchok and develop it within the same installation.

