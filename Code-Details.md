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

> **mask_traj.m**

This code is used to generate a mask from the nuclear marker images and produce trajectories for the mother cells in each trap.
The image is divided into colN slices for each trap as columns.
Each column has a mask generated, and the cell with the lowest y-coord is identified as the mother cell.
Record the mother cell's position and fluorescence for all channels; and xy_pos and trap #.
Export masks and mask+phase overlay images.

By convention, the last fluorescence channel will always be the nuclear marker channel.

***

> **plot_data.m**

run_plot_data.m takes the trajectories produced by mask_traj.m and combines that with manually curated data for when a cell has died to visualize traces.
This input config file contains the start/end frames of each cell's lifespan and the times of budding. The filename is of the pattern of xy01_lifespan.txt and has a data format of cell#,start,end,bud1,bud2...
Basically, this function is a wrapper for the individual plotting scripts based on it. It horizontally concatenates every position's trajectories into all_traj; it also adds the manually curated lifespan data into a cell matrix, with the data being a cell for every position.

***

> **data_single.m**

For now, we are also manually curating the cell cycle count, but once the Whi5 reporter is integrated, this can be automatically determined based on its localization. Plots trajectories for every cell of the input xy positions in its own subplot, along with vertical lines marking the times of cell budding.