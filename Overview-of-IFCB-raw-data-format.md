## Files and file naming

IFCB collects data for a sample and stores it in three files:

* The header file, containing metadata
* The ADC file, containing non-image data
* The ROI file, containing image data

File names include the date and time that the sample was run, and the instrument number identifying the IFCB that ran the sample.

Here's an example set of file names:

```
D20150314T123456_IFCB102.hdr
D20150314T123456_IFCB102.adc
D20150314T123456_IFCB102.roi
```

These three files contain all data for a sample run on March 14, 2015 at 12:34:56, by IFCB 102. The `.hdr` file contains metadata, the `.adc` file contains non-image data, and the `.roi` file contains image data.