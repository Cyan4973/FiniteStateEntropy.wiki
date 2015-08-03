### Huff0
- Optimize Jump table ?
  + creates variable size header => place at the end => impact on speed
- Investigate delta coding for headers

#### Huff0 Research :
- Huff0 into its own file ? (`huff0.c`, `huff0.h`)
- Stream interleave to avoid jumptable ?
  + Seem to require branching
- forward direction ?

### FSE

#### FSE Research :
- See if _fast_ decoder property can be kept internal (removed from API)
- Optimize headers
- Store symbol value into initial state value 
  + if no negative impact on speed
  + but then, to detect end : Req nb of symbols to regenerate
