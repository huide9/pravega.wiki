here is the draft for how I plan t fix the issue#2668:

1. what to be verified

    • consistency – the segments’ key space should full fill the `full key space` definition of the given stream<br>
    • overlapping - this can use the key space to verify too; each segment has its `range` ruled by `keyStart` and `keyEnd` <br>
    • ordering    - <br>

2. what does client need for the verification

    • `full key space` definition for the given stream<br>
    • Each segment contains `keyStart` `keyEnd` which can be used for key-space for the segment<br>
    • offsets of each segment<br>
    • stream cut predecessor  <br>

Proposed solution:

consider 2 situations: 
a). no segment split and merge
say any 2 stream cuts (SC1 {Si:off,Sj:off,Sk:off}, SC2{Si:off,Sj:off,Sk:off}) for the given stream: 

note: * both cuts contain Si, Sj, Sk indicate that the 2 cuts are located on same segments of a stream.

if:       SC1 < SC2 
there is:    SC1.Si:off < SC2.Si:off 
          && SC1.Sj:off < SC2.Sj:off 
          && SC1.Sk:off < SC2.Sk:off  

 

b). if there’s segments merge/split:

giving: SC1 {Sa:off,Sb:off,Sc:off}, SC2{Sx:off,Sy:off,Sz:off}

for each segment ( S(n), n∈{a,b,c}  ) in SC1, and each segment ( S(m),   m∈{x,y,z} ) in SC2;

    if SC2 is valid successor of SC1: 

        if keyspace of S(m) is included in (split) or overlapped with (partially included - split 
        and then merge) S(n), 
	
	    SC1.S(n) < SC2.S(m)  // (`creationEpoch` or `creationTime` can be used)
	
    if SC1.S(n) and SC2.S(m) are the same segment  // (same key range)
        goto a) 
	
