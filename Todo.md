- Compression could be attempted even if dstSize < maxBound, with additional bound checks
- Store symbol value into initial state value 
  + if no negative impact on speed
  + but then, how to detect end ? Req nb of symbols to regenerate
