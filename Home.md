**fitBrowser** is a Python utility that produces a folder of web viewable images of all of the FITS files (that contain image data) in a certain directory. 

Overview: Run 'fitsBrowser' in a folder where you have a load of FITS files that contain image data. It will inspect each file in the folder and try to find image (bitmap) data. If it finds something, it will generate a PNG version of the image and a thumbnail and also create an 'index.html' file that can be opened with a browser so that you can quickly run through the images. 

## Installation

1. Download the repository using `git clone https://github.com/rashley2712/fitsBrowser`.

2. Make sure that `fitsBrowser.py` is in your `$PATH`. 

3. Add the install path to your `$PYTHON_PATH` environment variable.

4. Run `fitsBrowser.py -h` for command-line options.

5. fitsBrowser.py needs to know where the code has been placed on your machine. This is so that it can copy some of the HTML related files to the final output directory. This is specified in the command-line option `--installpath` or can be configured in the `~/.config/fitsBrowser/fitsBrowser.conf` file.

## Requirements

`fitsBrowser` is written and tested in Python2.7. It has *not* been tested in Python3 yet. 

`fitsBrowser` requires the following modules to be installed.

* `Numpy`
* `Scipy`
* `Astropy`
* `Pillow` PIL Imaging library.
