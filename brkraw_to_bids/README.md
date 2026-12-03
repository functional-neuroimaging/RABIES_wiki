# Raw file conversion and BIDS formatting using brkraw

## Prepare a dedicated python environment, how to prepare the excel sheet to run the conversion, and how run the conversion
Here's how you can create a dedicated conda environment and install `brkraw` inside, and the set of commands that are run to create the BIDS directory:
```sh
conda create -n brkraw python=3.7 #we're using an old python version because also the brkraw version that we want is an older one
conda activate brkraw
pip install brkraw==0.3.11 # this is the version that supports excel file based conversion

brkraw bids_helper <input_directory_with_your_bruker_files> <name_of_xlsx_file> -f xlsx # generates <name_of_xlsx_file>.xlsx for the conversion (give the name without extension, brkraw adds it)
############################## Check and edit your excel file (see below) ##############################
brkraw bids_convert <input_directory_with_your_bruker_files> <path_to_xlsx_file> -o <path_to_directory_for_converted_scans>
```
Use the same `<input_directory_with_your_bruker_files>` for `bids_helper` and `bids_convert`, and don't move the Bruker folders in between: `bids_convert` only converts the rows whose `RawData` column matches the folders it finds. The output directory must be new (or empty): `bids_convert` stops if a `participants.tsv` file is already there.

## Filling in the excel sheet

`bids_helper` writes **one row per scan found in each raw Bruker folder** (localizers are skipped). Each row it keeps will become one NIfTI file. Your job is to (1) find which rows are the scans you want, (2) delete all other rows, and (3) fill in the BIDS columns of the rows you keep.

You should also consult this pre-existing documentation https://github.com/CoBrALab/documentation/wiki/bruker2nifti-conversion, which provides instructions on how to fill each column of the excel sheet with an example.

### 1. Identify the right scans
You will need to gather the necessary information from the dataset datasheet that contains the MRI acquisition details, where the header generally looks like this:

<img width="689" height="1026" alt="image" src="https://github.com/user-attachments/assets/e8362d70-69ce-48fb-a418-8b48aa27cc52" />

The header should be listing which set of scans that were acquired at each session, in this example the last one EPI_...Pv6 (NR=2200) is the most important, as this is the main functional scan. There is also a structural scan '4CH_RARET2STD_400um' that could be used. The next column gives the scan number, which corresponds to the order in which the scan was acquired (here it is saying to use 'E5' as the functional image). The E number is what goes in the **`ScanID`** column of the excel sheet (E5 → `ScanID` 5); `RecoID` is the reconstruction number and is normally 1, leave it as `bids_helper` filled it. **HOWEVER, YOU CANNOT TRUST THAT THIS SCAN NUMBER IS ALWAYS RIGHT FOR ALL SCANS IN THE DATASET, AND YOU SHOULD ALWAYS CONFIRM BY SCROLLING DOWN TO INSPECT THE DATA FOR EACH INDIVIDUAL SCAN**. You scroll below, and you can consult each session like this:

<img width="1176" height="779" alt="image" src="https://github.com/user-attachments/assets/95387970-1994-4b67-b2d5-7fae422123c8" />
Here for ag220801a, the functional scan is E5 (meaning `ScanID` 5) and the anatomical scan 'RARET2' is E4 (i.e. `ScanID` 4), the same as in the general instructions. But for ag220802b to the right, you can see it is labeled as E9, meaning you should keep the row with `ScanID` 9 for that scan - you must doublecheck for all of them. Also look out for scans flagged as failed or repeated in the datasheet notes.

#### How to double check the scan metadata

The folders containing the raw data (that you transferred from the NAS) are organized as follows: each folder (ag220801a) corresponds to one session, each subfolder (e.g. '5') corresponds to one scan ('5' refers to scan E5). If you're not sure whether the right scan was recorded on the datasheet or you just want to double check, go inside the scan folder and click on the file called 'method'. This file can be opened in any text editor or vscode and it contains a list of all sequence parameters.

On line 9 of the file you can see the type of sequence (an EPI if it was a functional scan, a RARE if it was anatomical). 

On line 20 of the method file you can see the number of repetitions (aka the number of timepoints in the functional scan). If it says ##$PVM_NRepetitions=1 that means only 1 timepoint was acquired (it was a test scan and not the real one). Make sure the number of timepoints and other scan information matches what you expect. 

<img width="722" height="487" alt="Screenshot 2026-12-03 1120531" src="https://github.com/user-attachments/assets/96c384fc-7f4b-46dd-9a04-226bd59b3f2f" />

### 2. Delete the rows you don't want
Every row left in the sheet is converted. Delete the whole row for every scan you don't want (e.g. the EPI test scans, field maps, extra anatomical scans). Don't delete or rename any column.

### 3. Fill in the columns
| Column | What to put |
|---|---|
| `RawData` | Name of the raw Bruker folder (e.g. `20211001_104832_ed211001a_ed211001a_1_1`). Filled by `bids_helper`; **don't edit**. |
| `SubjID` | Subject ID, becomes `sub-<SubjID>`. Letters and numbers only: no `_`, `-` or spaces (`bids_helper` replaces `_` by the word `Underscore`, so fix those). Use the same value on every row from the same Bruker folder. |
| `SessID` | Session ID, becomes `ses-<SessID>`. Use it if animals were scanned more than once (e.g. `1`, `2`); letters and numbers only. Either fill it on **all** rows or leave it empty on **all** rows. |
| `ScanID`, `RecoID` | Filled by `bids_helper`; use `ScanID` to find the right row (see step 1). |
| `DataType` | `func` for the EPI scans, `anat` for the anatomical scan. |
| `modality` | `bold` for `func` rows, `T2w` for `anat` rows. **Don't leave it empty**: brkraw would then name the functional file after the Bruker method (e.g. `_EPI.nii.gz`), and RABIES will not find it. |
| `run` | If a session has several functional scans, number them `1`, `2`, ... in the order they were acquired. Leave it empty for the anatomical scan. |
| `acq` | Optional label added to the file name, e.g. `RARE` for the anatomical scan and `EPI` for the functional scans (gives `_acq-RARE_T2w`, `_acq-EPI_bold`). Letters and numbers only. |
| `task` | Optional, e.g. `rest`, and can be left empty. Letters and numbers only, max 10 characters. If you use it, see the note below on `run`. |
| `ce`, `rec`, `dir`, `Start`, `End` | Leave empty. |

Example of a finished sheet, from a dataset that was converted successfully (two sessions; one anatomical and several functional scans per session):

| RawData | SubjID | SessID | ScanID | RecoID | DataType | task | acq | ce | rec | dir | run | modality | Start | End |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 20211001_104832_ed211001a_ed211001a_1_1 | B620FRLmCherry | 1 | 4 | 1 | anat | | RARE | | | | | T2w | | |
| 20211001_104832_ed211001a_ed211001a_1_1 | B620FRLmCherry | 1 | 13 | 1 | func | | EPI | | | | 1 | bold | | |
| 20211001_104832_ed211001a_ed211001a_1_1 | B620FRLmCherry | 1 | 14 | 1 | func | | EPI | | | | 2 | bold | | |
| 20211001_104832_ed211001a_ed211001a_1_1 | B620FRLmCherry | 1 | 15 | 1 | func | | EPI | | | | 3 | bold | | |
| 20211107_163028_ed211107d_ed211107d_1_1 | B620FRLmCherry | 2 | 5 | 1 | anat | | RARE | | | | | T2w | | |
| 20211107_163028_ed211107d_ed211107d_1_1 | B620FRLmCherry | 2 | 8 | 1 | func | | EPI | | | | 1 | bold | | |
| 20211107_163028_ed211107d_ed211107d_1_1 | B620FRLmCherry | 2 | 9 | 1 | func | | EPI | | | | 2 | bold | | |

This gives, for example, `sub-B620FRLmCherry/ses-1/anat/sub-B620FRLmCherry_ses-1_acq-RARE_T2w.nii.gz` and `sub-B620FRLmCherry/ses-1/func/sub-B620FRLmCherry_ses-1_acq-EPI_run-01_bold.nii.gz`. Note that the same subject can have a different Bruker folder (`RawData`) for each session; what links them is the `SubjID`.

**Note on `run`**: brkraw only adds `_run-XX` to file names that would otherwise be identical (same subject, session, `task`, `acq` and `modality`). If you leave `task` empty, all functional scans of a session share the same name, so they all get their `run` number. If you fill `task` and a session has only one scan of a given task, that scan gets no `run` number. RABIES then finds several functional scans with the same subject, session and (missing) run, and stops.

Save the file as `.xlsx` (excel may propose another format when saving).

## Double-check the excel sheet before converting
Before running `bids_convert`, go through the sheet and check that:
- there is one row per scan you want to convert, and no other rows (compare with the dataset datasheet, scan by scan);
- each `ScanID` matches the scan number you confirmed for that animal in the datasheet;
- `DataType` is `func` or `anat` on every row, and `modality` is `bold` for `func` rows and `T2w` for `anat` rows;
- `SubjID` (and `SessID`, `acq`, `task` if used) contain only letters and numbers, and `SubjID` is the same on all rows of a given Bruker folder;
- `SessID` is filled on all rows or on none;
- each subject/session has exactly one `anat` row (unless you will run RABIES with `--bold_only`), and its `func` rows have different `run` numbers;
- column names and `RawData` were not changed.

After the conversion, check the output folder:
```sh
tree <path_to_directory_for_converted_scans>
```
```
bids_dataset/
├── dataset_description.json
├── participants.json
├── participants.tsv
├── README
├── sub-B620FRLmCherry
│   ├── ses-1
│   │   ├── anat
│   │   │   └── sub-B620FRLmCherry_ses-1_acq-RARE_T2w.nii.gz
│   │   └── func
│   │       ├── sub-B620FRLmCherry_ses-1_acq-EPI_run-01_bold.nii.gz
│   │       ├── sub-B620FRLmCherry_ses-1_acq-EPI_run-02_bold.nii.gz
│   │       └── sub-B620FRLmCherry_ses-1_acq-EPI_run-03_bold.nii.gz
│   └── ses-2
│       ├── anat
│       │   └── sub-B620FRLmCherry_ses-2_acq-RARE_T2w.nii.gz
│       └── func
│           ├── sub-B620FRLmCherry_ses-2_acq-EPI_run-01_bold.nii.gz
│           └── sub-B620FRLmCherry_ses-2_acq-EPI_run-02_bold.nii.gz
...
```
Open a few images (e.g. with ITK-SNAP or `fsleyes`) to confirm that the `bold` file is the 4D EPI with the expected number of volumes (e.g. 2200) and the `T2w` file is the anatomical scan. You can also run the [BIDS validator](https://bids-standard.github.io/bids-validator/) on the folder; it runs in your browser and does not upload your data.

> **Pro tip: confirm that your BIDS dataset fits what RABIES expects.** A BIDS folder can be valid and still not be read the way you want by RABIES. By default, RABIES:
> - only reads files inside `sub-*` folders;
> - takes as functional images the files ending in `_bold.nii.gz` (or `_cbv.nii.gz`), and as anatomical images the files ending in `_T2w.nii.gz` (or `_T1w.nii.gz`); other files are ignored;
> - needs **exactly one** anatomical image per subject (and per session, if there are sessions), unless you run with `--bold_only`, which ignores anatomical images;
> - stops if two functional images share the same subject, session and run (e.g. `task-rest_bold` and `task-rest2_bold` without `run-` numbers): give them different `run` numbers;
> - if you only want a subset of the files (e.g. a single task), use `--bids_filter` with a JSON file (see the RABIES documentation and `rabies preprocess --help`), or `--inclusion_ids`/`--exclusion_ids`.
>
> At the start of `rabies preprocess`, RABIES prints a warning if the folder is not BIDS compliant; it still runs, so read that warning. Check in the log and in the outputs that the number of functional scans RABIES found matches the number of scans in your dataset.

## Why not use the latest version of brkraw?

There is almost no BIDS support on the latest version, (as of March 12, 2026). It seems that they are in the process of developing a brkraw tool for bids.
This is because they realized that BIDS specs are constantly evolving and they don't have the capacity to keep updating the brkraw package to keep up with them. To use the latest version, we have to either convert files one by one or the correct subject name needs to be specified when creating the subject in Paravision (which the gozzi lab doesn't do) ie the metadata needs to be correct.

However, for our purposes, their old version of the package worked well (the 0.3.11). It produces an excel file with bids related columns that you can easily modify. Then, simply provide this excel file and it will convert + rename your raw bruker files according to what is in the excel sheet. While it may be insufficient for other complex MRI modalities, for simple EPI and anatomical scans, it works well.
