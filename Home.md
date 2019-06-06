![SWAL Logo](https://user-images.githubusercontent.com/30326591/59055038-cf18a600-8849-11e9-9ee4-a86e9bdc848f.JPG)
# Airgun Detector

To run the airgun detector:

1. Download the Airgun-Detector and Triton folder and add it to your computer. 
2. Open up MATLAB and add the Airgun-Detector and the Triton folder to your path. Make sure that Triton is in your MATLAB path as well otherwise you will probably get a MATLAB error:

__`Undefined function 'utFindFiles' for input arguments of type 'cell'.`
`Error in xcorr_explosion_p2_v3 (line 26)`
`[PathFileList, FileList, PathList] =`__

3. Open the script "**xcorr_airgun_df100.m**" from the Airgun-Detector file folder.
4. Important lines to edit within the script are:
 - Line 19: Selects the input folder with all of the .xwav files to run through the detector. 
 - Line 20: Saves and names the detector files to a different folder than the input folder.
 - Line 30: Makes sure that the pathway to the airgun template is correct (this template .mat file is saved in the 
   airgun detector code folder).
5. Hit run, selecting the df100 folder containing the xwav files. 
6. The detector will begin. Detection mat files are generated in an "Airguns" folder created in the df100 folder. 
7. If you want to convert the detection mat files into times when airguns occurred, use **merge_airguns_one_file.m** 

Note: You will have to convert these times from CVS format to a date format in Excel!
