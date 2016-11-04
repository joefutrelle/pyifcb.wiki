Each sample bin contains metadata, represented as a set of key/value pairs called "headers". This metadata is available as a dict using the `headers` property of a sample bin. There are a variety of header keys, and they may vary from one instrument to the next. This example prints out the `temperature` header field:

```python
print 'Temperature is %.3f' % sample_bin.headers['temperature']
```