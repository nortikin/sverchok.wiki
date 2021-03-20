Sverchok can use several external libraries, that provide some mathematical or other functions. We call such libraries "Dependencies". When these libraries are available, you will be able to use much more nodes in Sverchok. If you do not need all these features, you can skip installation of dependencies, or install only some of them.

One thing you will have to install anyway if you want to use these external libraries is
[pip][6]. All libraries are installed with it.

## Simple dependencies installation UI

Some of dependencies can be installed easily, by just running `pip`. For such
dependencies, Sverchok supports easy-to-use installation user interface.
To use it, navigate to Edit => Preferences, then locate Sverchok
preferences under Addons section; then navigate to the "Extra Nodes" tab:

![Settings](https://user-images.githubusercontent.com/284644/92996779-93c65600-f527-11ea-8b88-1ea3b2bc4559.png)

The dialog shows current status of all dependencies. For dependencies that can
be installed by `pip`, but are not yet installed, this dialog will show an
"Install" button. You'll have just to press the button and wait for when
Blender will say that the library is installed. If there will be any errors
during installation, Blender will report it and print details into console
output.

For dependencies that can not be installed that easily, the dialog contains a
button which opens the browser on an official web site of corresponding
library, so you can find installation instructions.

The following sections of this document will be useful if you can not install
the library by pressing the button. For libraries that can not be that easily
installed by `pip`, this document contains only short instructions. Please
refer to web sites of corresponding libraries for complete instructions and
support.

All commands provided in this document are for Linux-based systems. For Windows
and MacOS, commands may differ a bit, but the general idea will be the same.

## Install pip

In some cases, it may appear that Blender's python already knows about your
system's installation of python (python is usually installed by default on most
Linux distros). In such cases, you may use just `pip install something` to
install libraries.

There are two known ways to install `pip` into Blender.

### Option 1

This I tested on latest Blender 2.81 builds. The similar instructions should
work for other Blender 2.8x versions.

    $ /path/to/blender/2.xx/python/bin/python3 -m ensurepip
    $ /path/to/blender/2.xx/python/bin/python3 -m pip install --upgrade pip setuptools wheel

(exact name of `python` executable depends on specific blender build).

### Option 2

If, for some reason, Option 1 does not work for you (on some system Python says
`no module named ensurepip`), then you have to do the following:

1. Download [get-pip.py][13] script
2. Run it with Blender's python:

    $ /path/to/blender/2.xx/python/bin/python3.7m /path/to/get-pip.py

Please refer to [official pip site][14] for official installation instructions.

## Install SciPy

    $ /path/to/blender/2.xx/python/bin/python3.7m -m pip install -U scipy

The following nodes become available only when you install SciPy:

* Intersect Curve with Plane
* RBF Curve
* Nearest Point on Curve
* Catenary Curve
* Interpolate Curve Frame
* Approximate Bezier Curve
* Ortho Project on Curve
* Curve Extremes
* Minimal Scalar Field
* Minimal Vector Field
* Minimal Surface
* Minimal Surface from Curve
* Intersect Curve with Surface
* Surface Raycast
* Nearest Point on Surface
* Ortho Project on Surface
* Surface Extremes
* Implicit Surface Raycast
* Voronoi 3D
* Delaunay 3D
* Voronoi on Sphere

The following nodes can optionally use SciPy:

* Mesh Normal Field
* Interpolating Surface

## Install SciKit-Image

    $ /path/to/blender/2.xx/python/bin/python3.7m -m pip install -U scikit-image

The following nodes become available only when you install SciKit-Image:

* Marching Squares
* Marching Squares on Surface
* Scalar Field Graph

The following node can optionally use SciKit-Image:

* Marching Cubes

## Install Circlify

    $ /path/to/blender/2.xx/python/bin/python3.7m -m pip install -U circlify

The following node becomes available only when you install Circlify:

* Circlify

## Install PyMCubes

This is more complex. First, you have to install [Cython][7]:

    $ /path/to/blender/2.xx/python/bin/python3 -m pip install Cython

Then you have to set up a build environment for Cython. You will need 1) to
install development files for Python (such as `Python.h` and others), and 2) to
explain Blender's python where to find them. **Note**: you have to have headers
for exactly the same version of Python that your Blender build is using.

On Debian/Ubuntu, you can install Python's development files by `apt-get
install libpython3.7-dev` for `python3.7m` used in Blender 2.80/2.81. On other
Linux distros, the command will be similar. On Windows or MacOS this can be
more tricky, I did not try.

You have to somehow tell Blender's built-in python where to look for headers.
I've found the simplest way is to do

    $ ln -s /usr/include/python3.7m/* /path/to/blender/2.xx/python/include/python3.7m/

There may be more correct way, but I do not know it.

After that, you can install PyMCubes by

    $ /path/to/blender/2.xx/python/bin/python3.7m -m pip install -U PyMCubes

The following node can optionally use PyMCubes:

* Marching Cubes

## Install Geomdl

In the simplest case, you can install Geomdl by

    $ /path/to/blender/2.xx/python/bin/python3.7m -m pip install -U geomdl

but this way you will get pure-python library, which is very slow. If you want
it fast, then you have to install Cython (see previous paragraph for
instruction). After you installed Cython, you can install "cythonized" geomdl
as it is described in [Geomdl instruction][9]:

    $ /path/to/blender/2.xx/python/bin/python3 -m pip install geomdl --install-option="--use-cython"

### Windows
To get geomdl to compile

After you install Cython via pip...

Install the same version of Python that your install of Blender uses from [python.org][18]
* Blender 2.9 == [Python 3.7][19]

This will give you the /includes and /libs. Make sure on the Advanced screen of the installer you choose 'Precompile standard library' and 
'Download debugging symbols'
After install is complete, open up a Command Prompt (not Powershell). You will be making symbolic links from the /libs and /include from the python installation.

* For the ```/libs``` directory
```
mklink /D "C:\Program Files\Blender Foundation\Blender 2.90\2.90\python\libs" "C:\Users\<username>\AppData\Local\Programs\Python\Python37\libs"
```

* For the ```/include``` directory
```
mklink /D "C:\Program Files\Blender Foundation\Blender 2.90\2.90\python\include" "C:\Users\<USERNAME>\AppData\Local\Programs\Python\Python37\include"
```
You should now be able to install geomdl with ```--use-cython``` arguments

The following nodes become available only when you install Geomdl:

* Approximate NURBS Curve
* Approximate NURBS Surface
* Interpolate NURBS Surface
* Quads to NURBS
* NURBS to JSON
* JSON to NURBS

The following nodes can optionally use Geomdl:

* Build NURBS Curve
* Build NURBS Surface
* Interpolating Surface
* Interpolate NURBS Curve
* NURBS In

## Install FreeCAD py3lib 

You have to use FreeCAD of version 0.18 (0.19 could not work).

### Linux:  

1. Install FreeCAD (or just it's libraries, that will be enough):

    $ sudo apt install libfreecad-python3-0.18    

Note that in Ubuntu there is a [bug](https://bugs.launchpad.net/ubuntu/+source/freecad/+bug/1866914) in FreeCAD package; so if you are having error messages like `libnglib.so: no such file or directory`, then to work around this bug, you have to do the following:

    $ sudo apt install libnglib-6.2.1804    
    $ sudo echo '/usr/lib/x86_64-linux-gnu/netgen' >> /etc/ld.so.conf.d/x86_64-linux-gnu.conf  
    $ sudo ldconfig  

2. In Sverchok preferences dialog, in the "FreeCAD python path" field, enter `/usr/lib/freecad-python3/lib/` and press the "Set Path" button.
3. Restart Blender.

### Windows: 

Download and install [FreeCAD for Windows][17]

Add sverchok freecad-python3-lib path:  

    ...\conda-0.18.3\bin  

### MacOS
The current version of FreeCAD has a different version of Python (3.8) so you must use ```conda-forge``` to retrieve a version compiled against Python 3.7.

Follow the [recipe at FreeCAD Web][20]

While it is ```activated``` type ```which freecad``` and use this path for the sverchok FreeCad lib path in Preferences. Don't forget to press 'Set Path' before closing the dialog. Restart Blender to take effect.

## Side extending packages

Full list placed [here][25]

#### Ladybug 
[Repository is here][21], but [install addon from here][22]. Ladybug is a Python library to load, analyze and modify EnergyPlus Weather files (epw).

#### IFC 
[IFC nodes here][22]. IFC is schema for architects BIM model to be shared. All significant BIM software supports IFC import/export.

#### Sverchok-extra 
[Additional extra nodes here][23] with own curve/surface/solids/fields/list nodes.

## Frequently Asked Questions

### I can't install dependencies on Windows

It can appear that the problem is in filesystem permissions. Try running Blender from an administrator account and install dependencies in this mode.

Another possibility is to use a prepared [archive with Python libraries][24]. Zip archive is to be unpacked into `..\Blender 2.**\2.**\python`. For FreeCAD libraries installation, specify `\Blender 2.**\2.**\python\lib\site-packages\conda-0.18.3\bin`.

This archive was tested to be working with Blender versions since 2.83 to 2.92.

If you experience some problems with use of this Zip archive, please report them in a github issue.

## I can't install dependencies on Linux, while using Blender installed from Snap

Snap creates readonly file system, so you can't put depencencies into it. The only way known to work reliably is to not use Blender from Snap for Sverchok, if you want to use depencencies. The recommended way is to just download Blender's `tar.xz` from blender.org and unpack it.

## Pip install says that the package is already installed, but Sverchok can't see it

It can appear that you have the package installed into your system-wide or user-wide Python installation, for example into `~/.local/lib/python/...`. In this case Pip will see that the package is installed, but Sverchok will not be able to access it. Try to run

```
$ python3.7 -m pip uninstall $PACKAGENAME
```

(using your system's python, not blender's one), and then install the package again with Blender's python

    $ /path/to/blender/2.xx/python/bin/python3 -m pip install $PACKAGENAME

This time you should see that pip is actually installing package.

### Other troubles with pip
If you admit some kind of errors with pip, you can try:      
Wipe all versions of pip from `2.90\python\lib\site-packages` and then run `2.90\python\bin> ./python.exe -m ensurepip -U`    




[1]: http://blender.org
[2]: https://github.com/nortikin/sverchok
[3]: https://onurraufbingol.com/NURBS-Python/
[4]: https://scipy.org/
[5]: https://scikit-image.org/
[6]: https://pypi.org/project/pip/
[7]: https://cython.org/
[8]: https://github.com/pmneila/PyMCubes
[9]: https://nurbs-python.readthedocs.io/en/latest/install.html
[10]: https://github.com/portnov/sverchok-extra/archive/master.zip
[11]: https://github.com/portnov/sverchok-extra/wiki/Fields
[12]: https://github.com/orbingol/rw3dm
[13]: https://bootstrap.pypa.io/get-pip.py
[14]: https://pip.pypa.io/en/stable/installing/
[15]: https://github.com/elmotec/circlify
[16]: https://en.wikipedia.org/wiki/Differentiable_curve#Frenet_frame
[17]: https://github.com/FreeCAD/FreeCAD/releases/download/0.19_pre/FreeCAD_0.19.23323-Win-Conda_vc14.x-x86_64.7z
[18]: https://www.python.org
[19]: https://www.python.org/downloads/release/python-377/
[20]: https://forum.freecadweb.org/viewtopic.php?f=42&t=46144&start=10#p397181
[21]: https://github.com/ladybug-tools/ladybug-blender
[22]: https://blenderbim.org/download.html
[23]: https://github.com/portnov/sverchok-extra
[24]: https://yadi.sk/d/GkxlG9udNfWdfw
[25]: https://github.com/nortikin/sverchok/wiki/Sverchok-Extensions