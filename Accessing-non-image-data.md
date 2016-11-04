Non-image data (a.k.a. ADC data) is accessible in two ways:

1. As a `Pandas` `DataFrame`, and
1. Using a sample bin's dict-like interface

## Pandas

For aggregate operations, the most efficient way to use ADC data is using the `Pandas` interface. This data is accessible as the `adc` property of each sample bin. This example computes the average "grab time" across all targets in a sample bin:

```python
import numpy as np

adc = sample_bin
np.mean(adc[b.GRAB_TIME_END] - adc[b.GRAB_TIME_START])
```