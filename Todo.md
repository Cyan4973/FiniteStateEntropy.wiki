#### General

- Consider adding a _famous_ arithmetic coder, for comparison
- Provide shannon limit in benchmark samples

#### Huff0
- Optimize Jump table ?
  + variable size jTable => place at the end => impact on speed
- Investigate delta coding for headers

##### Huff0 Research :
- Dedicated HUF_count(), which just redirects to FSE_count(), for the sake of more consistent API ?
- 4-streams / 1-stream comparison vs SrcSize
- forward direction ?
- dedicated bistream (for speed ?)
- Stream interleave to avoid jumptable ?
  + Seem to require branching

#### FSE

##### FSE Research :
- FSE_count() : test at various sizes
- Optimize headers
- improve performance at -O2 settings
- Store symbol value into initial state value 
  + if no negative impact on speed
  + but then, to detect end : Req nb of symbols to regenerate
- count for small srcSize
- table reuse : differentiate table size vs used table size