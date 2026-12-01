# Raw file conversion and BIDS formatting using brkraw

## Prepare a dedicated python environment and run the conversion
Here's how you can create a dedicated conda environment and install `brkraw` inside, and the set of commands that are run to create the BIDS directory:
```sh
conda create -n brkraw python=3.7 #we're using an old python version because also the brkraw version that we want is an older one
conda activate brkraw
pip install brkraw==0.3.11 # this is the version that supports excel file based conversion

brkraw bids_helper <input_directory_with_your_bruker_files> <name_of_xlsx_file> # generates the excel file for convertion
############################## Check and edit your excel file ##############################
brkraw bids_convert <path_to_bruker_scans> <path_to_xlsx_file> -o <path_to_directory_for_converted_scans>
```
You should also consult this pre-existing documentation  https://github.com/CoBrALab/documentation/wiki/bruker2nifti-conversion, which provides more thorough instructions, and an example for how to edit the excel file. You should pay particular attention for how you should edit the excel file - you should find the necessary information on the lab's datasheet excel file associated with the dataset you want to convert. You will find there details that list which types of scans were acquired at each scanning session, and you should pay particular attention to which RecoID you want to include for a given raw data folder so that you keep only the fMRI and structural image you want. 

<img width="689" height="1026" alt="image" src="https://github.com/user-attachments/assets/e8362d70-69ce-48fb-a418-8b48aa27cc52" />

As in this example above, at the top of the datasheet there is usually some general information about the scans that are most relevant for the dataset,here it is saying to use 'E5' as the functional image, this means the RecoID should be 5 in general.
**HOWEVER, YOU SHOULD ALWAYS CONFIRM THAT THIS IS TRUE FOR EACH INDIVIDUAL SCAN ID BELOW, BECAUSE SOMETIMES THERE ARE EXCEPTION WHERE THE RECOID WILL BE DIFFERENT FOR SOME SCANS***. You scroll below, and you can consult each scan like this:
<img width="1176" height="779" alt="image" src="https://github.com/user-attachments/assets/95387970-1994-4b67-b2d5-7fae422123c8" />
Here for ag220801a, the functional scan is E5 (meaning RecoID 5) and the anatomical scan 'RARET2' is E4 (i.e. RecoID 4), the same as in the general instructions. But for ag220802b to the right, you can see it is labeled as E9, meaning you should put RecoID 9 for that scan - you must doublecheck for all of them.

## Why not use the latest version of brkraw?

There is almost no BIDS support on the latest version, (as of March 12, 2026). It seems that they are in the process of developing a brkraw tool for bids.
This is because they realized that BIDS specs are constantly evolving and they don't have the capacity to keep updating the brkraw package to keep up with them. To use the latest version, we have to either convert files one by one or the correct subject name needs to be specified when creating the subject in Paravision (which the gozzi lab doesn't do) ie the metadata needs to be correct.

However, for our purposes, their old version of the package worked well (the 0.3.11). It produces an excel file with bids related columns that you can easily modify. Then, simply provide this excel file and it will convert + rename your raw bruker files according to what is in the excel sheet. While it may be insufficient for other complex MRI modalities, for simple EPI and anatomical scans, it works well.
