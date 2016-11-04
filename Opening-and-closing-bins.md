Because IFCB data is stored in files, the files must be opened in order to read data from them, and then must be closed. This is typically done using a sample bin's context manager interface, which is invoked using the `with` statement. Reading data is then done within the code block under the `with` statement, and after that code block runs (or fails), `pyifcb` will close all open data files. In this example, a set of files is opened, the first image is read, and the files are closed.

```
import ifcb

PATHNAME = '/mnt/ifcb_data/D20170305T123456_IFCB107.adc'

with ifcb.open_raw(PATHNAME) as sample_bin:
    first = sample_bin.keys()[0]
    image = sample_bin.images[first]
```

If the sample bin is returned from a `DataDirectory`, then you should still use the context manager:

```
data_dir = ifcb.DataDirectory('/mnt/ifcb_data')

for sample_bin in data_dir:
    with sample_bin:
        first = sample_bin.keys()[0]
        image = sample_bin.images[first]
        ...
```