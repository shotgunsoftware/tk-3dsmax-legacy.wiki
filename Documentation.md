This engine connects Shotgun Pipeline Toolkit (Sgtk) and 3D studio Max. Shotgun will appear as a floating menu bar and will place itself in down the bottom of the UI layout at startup.

<center>
![Engine](images/3dsmax_engine.png) 
</center>

In order to use the Shotgun Toolkit with 3ds Max, you need to have the **3ds Max Blur Python Extensions** installed. You can find them here: http://code.google.com/p/blur-dev/wiki/Py3dsMax. The Engine currently supports versions 2012 and 2011 of 3ds Max.

**Warning!**: The Toolkit/3ds Max engine is not compatible with the most recent release of Blur Py3dsMax.  Please *do not* use BlurOffline_python27_2013-02-12_install_13312_64 until we have a chance to release an update.

We currently QA the engine against BlurOffline_python26_2013-01-28_install_13200_64.

### SSL Python Heap Walk Bug

If Python is running slowly in 3ds Max or if you notice a pause when 3ds Max starts, this is likely
to be because of a bug in the SSL libraries that ship with python. This bug only affects 
applications which have a significant memory footprint and is therefore not noticable most of 
the time. However, with something like 3ds Max it may be a problem. 

The solution is to replace the python ssl library with a patched version that contains an 
upgraded version of the ssl backend library. You can find the `_ssl.pyd` file here:

<center>
![Engine](images/ssl.png) 
</center>

And here is a replacement file to use for Python 2.6: <a href='./_ssl.pyd'>_ssl.pyd</a>

Make sure to make a backup copy of your existing file before making any changes to your system!



    
 