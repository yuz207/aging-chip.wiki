



## Code Details ##
- The macro automates the following:
  - Creates position subfolders in the working directory (e.g. `/xy01`) and channel subfolders (e.g. `/xy01/c1`) in every position subfolder
  - Makes a substack of the usable frames
  - Rotates this substack to align the traps vertically, and flips the stack upside down if necessary
  - Threshold the phase channel images and clear the area outside the traps
  - Subtracts background from the fluorescent channel images
  - Saves each processed channel stack and exports individual frames in their respective subfolders as `.tif` files
