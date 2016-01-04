#### General

make source code compatible with strict aliasing

#### Huff0
- Optimize Jump table ?
  + variable size jTable => place at the end => impact on speed
- Investigate delta coding for headers

##### Huff0 Research :
- Dedicated HUF_count(), which just redirects to FSE_count(), for the sake of more consistent API ?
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