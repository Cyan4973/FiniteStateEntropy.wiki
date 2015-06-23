- Ensure decoder works safely on malicious input
  + Almost completed; look into header reader
- Compression can be attempted with dstSize < maxBound
- Store symbol value into initial state value 
  + if no impact on speed
  + but then, how to detect end ? Req nb of symbols to regenerate
- Wpedantic C99
