#### General

make source code compatible with strict aliasing

#### Huff0
- Optimize Jump table ?
  + variable size jTable => place at the end => impact on speed
- Investigate delta coding for headers

##### Huff0 Research :
- Huff0 into its own file ? (`huff0.c`, `huff0.h`)
- Stream interleave to avoid jumptable ?
  + Seem to require branching
- forward direction ?

#### FSE

##### FSE Research :
- Optimize headers
- Store symbol value into initial state value 
  + if no negative impact on speed
  + but then, to detect end : Req nb of symbols to regenerate
- count for small srcSize
- table reuse : differentiate table size vs used table size