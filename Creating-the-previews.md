# Running fitsBrowser.py

Once you have [installed](https://github.com/rashley2712/fitsBrowser/wiki/Installation) the tool, you can run it from any folder containing a list of FITS files. The tool will search in the folder (and also its sub-folders) for any files matching the extension `.fits`, `.fit`, `.fits.gz` and `.fits.fz`. Note: This search pattern can be modified in the configuration and command line options. 

For a complete list of command-line options type `fitsBrowser.py -h`. 

By default `fitsBrowser.py` will create the preview files in the current folder. This is probably not desirable for most people, so you can specify the output path using the `--webpath` directory. 
