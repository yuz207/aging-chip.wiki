## User Guide ##

**Data pre-processing (ImageJ)**

1. Create a working directory for the experiment and move the image stacks into a subfolder named /data.
2. Measure the required parameters for ImageJ pre-processing. Save them in the correct format as `run_preprocess_config.txt` (see sample configs) and place this file in working directory root. 
3. Manually set the working directory path in the `run_preprocess.ijm` and run the macro. 
4. The macro automates the following:
  - Create subfolders for each channel
  - Makes a substack of the usable frames
  - Rotates this substack to align the traps vertically, and flips the stack upside down if necessary
  - Threshold the phase channel images and clear the area outside the traps
  - Subtracts background from the fluorescent channel images
  - Saves each processed channel stack and exports individual frames in their respective subfolders as `.tif` files
