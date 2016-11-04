## Files and file naming

IFCB collects data for a sample and stores it in three files:

* The header file, containing metadata
* The ADC file, containing non-image data
* The ROI file, containing image data

File names include the date and time that the sample was run, and the instrument number identifying the IFCB that ran the sample.

Here's an example set of file names:

```
D20150314T203456_IFCB102.hdr
D20150314T203456_IFCB102.adc
D20150314T203456_IFCB102.roi
```

These three files contain all data for a sample run by IFCB 102 on March 14, 2015 at 20:34:56 UTC. The `.hdr` file contains metadata, the `.adc` file contains non-image data, and the `.roi` file contains image data.

To be easily accessible, all three files for each sample should be placed in the same directory, which is what IFCB does on its internal hard drive.

## Caveats

Older pre-commercial IFCBs have a different file naming convention. Here's an example filename for one of these older IFCBs:

```
IFCB5_2016_032_012345.adc
```

This file would contain the non-image data for a sample taken by IFCB 5 on February 1, 2016 at 01:23:45 UTC.

Also, in some cases the data for one sample will be split into two sets of three files, where the timestamp on the second file indicates when the split occurred rather than when the initial sample run started.