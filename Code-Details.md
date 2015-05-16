> **run_preprocess.ijm**

The macro automates the following: 
  - Creates position subfolders in the working directory (e.g. `/xy01`) and channel subfolders (e.g. `/xy01/c1`) in every position subfolder
  - Duplicates raw image stack; makes a substack of the usable frames
  - Rotates these substacks to align the traps vertically, and flips the stack upside down if necessary
  - Threshold the phase channel images and clear the area outside the traps; apply the mask
  - Analyze particles to find bounding rectangle(s) of chip/trap features; use the upper bound & height of bounding rectangle to clear the area above/below, and fill the holes in rectangles above/below traps
  - Subtracts background from the fluorescent channel images
  - Saves each processed channel stack and exports individual frames in their respective subfolders as `.tif` files

The required format for variables in `run_preprocess_config.txt` is as follows:
  > xy positions to be processed (csv list) e.g. `01,02,03...`  
angle of rotation of each position (csv list) e.g. `-1.3,2.6,0...`  
start frame, end frame; range of usable frames e.g. `1,500`  
flag for vertically flipping stack to face 'up' (csv list) e.g. `1,1,0...`
lower and upper threshold limits e.g. `500,1500`  
phase channel prefix e.g. `c1`  
fluorescent channel prefixes (csv list) e.g. `c2,c3...`

***

> `mask_traj.m`

