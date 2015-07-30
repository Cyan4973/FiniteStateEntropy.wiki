### Huff0
- reorder header symbols for better header compression
- Optimize Jump table

#### Huff0 Research :
- Huff0 into its own file ? (`huff0.c`, `huff0.h`)
- Investigate delta coding for headers
- Stream interleave to avoid jumptable ?
- forward direction ?

### FSE
- Compression could be attempted even if dstSize < maxBound, with additional bound checks

#### FSE Research :
- Optimize headers
- Store symbol value into initial state value 
  + if no negative impact on speed
  + but then, to detect end : Req nb of symbols to regenerate
