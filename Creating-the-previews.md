Once you have [installed](https://github.com/rashley2712/fitsBrowser/wiki/Installation) the tool, you can run it from any folder containing a list of FITS files. The tool will search in the folder (and also its sub-folders) for any files matching the extension `.fits`, `.fit`, `.fits.gz` and `.fits.fz`. Note: This search pattern can be modified in the configuration and command line options. 

For a complete list of command-line options type `fitsBrowser.py -h`. 

By default `fitsBrowser.py` will create the preview files in the current folder. This is probably not desirable for most people, so you can specify the output path using the `--webpath` directory. 

Typical steps to creating a browseable repository of FITS files is as follows: 

1. Change to the directory containing the FITS files. eg. `cd /home/data/20160122`.
2. Run fitsBrowser with output going to the www folder. eg. `fitsBrowser.py --webpath /home/myusername/www/20160122`.
3. fitsBrowser completes with the message stating, `Point your browser at: file:///home/myusername/www/20160425/index.html`
4. Open this location in your favourite web browser. eg Chrome, Firefox, Safari or even Microsoft Edge.

* Browse the list of images. 
* Use buttons to change the view from list view to tabular view.
* Sort ascending, descending. 
* Preview the images by pressing the 'p' key. 
* Scroll through the images with the 'left' and 'right' arrow keys. 
* Filter the list of images using the 'Search' tool which will filter by filename and any extracted FITS headers.
* View the fully rendered PNG image by clicking on the image thumbnail, or by pressing 'Enter/Return' when previewing the image.


