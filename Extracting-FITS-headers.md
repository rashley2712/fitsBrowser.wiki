Selected FITS headers can be extracted from each FITS file and displayed in the preview tool. These FITS headers can also be used to filter out a subset of images in a view. 

In order to extract a set of FITS headers from each file. 

1. Create a text file with a list of the desired FITS headers. One per line. Lines starting with `#` are treated as comments. 
2. Save this file somewhere.
3. When running `fitsBrowser.py` specify this file using the `--headerlist` directive in the command-line options. 
4. fitsBrowser will search in each FITS file for these headers and save them for display alongside the thumbnails in the 'row' view. 
5. When using the search box at the top of the preview tool, these extracted fields will be used as searchable data.

