## User Guide ##

**Data pre-processing (ImageJ)**

1. Create a working directory for the experiment and move the image stacks into a subfolder named `/data`.
2. Measure the required parameters for ImageJ pre-processing. Save them in the correct format as `run_preprocess_config.txt` (see sample configs) and place this file in working directory root. 
3. Manually set the working directory path in the `run_preprocess.ijm` and run the macro. It will automatically create position subfolders in the working directory (e.g. `/xy01`) and channel subfolders (e.g. `/xy01/c1`) in every position subfolder.

**Mask generation and trajectory analysis (MATLAB)**

1. For every cell trap in each position, manually record the start and end frames of the mother cell's chronological life; and the frames in which a daughter cell buds from the mother. Save this info using the following format as `xy##_lifespan.txt` (see sample configs) and place this file in its respective position subfolder `/xy##`:
  - `cell_ID,start,end,bud1,bud2,bud3,etc.`
  - e.g. `01,1,298,10,27,46`
2. Open the `run_analysis.m` code and run the initialization section to specify which positions to analyze.
3. **(Optional)** Run the `register_frames.m` section if there is stage movement or drift that must be corrected.
4. Run the `mask_traj.m` section. This code will create `/mask_overlay` and `/mother_overlay` subfolders for each position, populate them with mask images for every frame, and output a `xy##_traj.mat` file containing the trajectories for each position. 
5. Run the `plot_data.m` section to generate plots for the trajectories of interest. 



## Code Details ##
- The macro automates the following:
  - Creates position subfolders in the working directory (e.g. `/xy01`) and channel subfolders (e.g. `/xy01/c1`) in every position subfolder
  - Makes a substack of the usable frames
  - Rotates this substack to align the traps vertically, and flips the stack upside down if necessary
  - Threshold the phase channel images and clear the area outside the traps
  - Subtracts background from the fluorescent channel images
  - Saves each processed channel stack and exports individual frames in their respective subfolders as `.tif` files
