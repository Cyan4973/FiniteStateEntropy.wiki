- Ensure decoder works safely on malicious input
  + Almost completed; look into header reader
- Compression can be attempted with dstSize < maxBound
- Store symbol into initial state value 
  + if no impact on speed
  + but then, no possibility to detect end without nb of symbols to regenerate
