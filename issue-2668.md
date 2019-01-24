here is the draft for how I plan t fix the issue#2668:

## a. what to be verified

    1. consistency – the segments’ key space should full fill the `full key space` definition of the given stream<br>
    2. overlapping - this can use the key space to verify too; each segment has its `range` ruled by `keyStart` and `keyEnd` <br>   
    3. ordering    - see the `proposed solution` below
*both 1 & 2 has been resolved by RecordHelper.validateStreamCut()

## b. what information does client need for the verification

    1 `full key space` definition for the given stream<br>
    2 Each segment contains `keyStart` `keyEnd` which can be used for key-space for the segment<br>
    3 offsets of each segment<br>
    4 stream cut predecessor  <br>

## Proposed solution for verify order
### consider 2 situations: 
#### 1). no segment split and/or merge
say for the given stream, any 2 stream cuts SC1 and SC2, represented as `SC1 {Si:off,Sj:off,Sk:off}, SC2{Si:off,Sj:off,Sk:off}` <br>

note: * both cuts contain Si, Sj, Sk indicate that the 2 cuts are located on same segments of a stream.

    if:       SC1 < SC2 
    there is:    SC1.Si:off < SC2.Si:off 
              && SC1.Sj:off < SC2.Sj:off 
              && SC1.Sk:off < SC2.Sk:off  

 
#### 2). if there’s segments merge/split:
for the given stream, 2 adjacent stream cuts SC1 and SC2, represented as <br>
`SC1 - {Sa:off,Sb:off,Sc:off}, SC2 - {Sx:off,Sy:off,Sz:off}`

    for each segment in stream cut SC1 - `S(n), n∈{a,b,c}`; each segment in SC2 - `S(m),m∈{x,y,z}`;

      if SC2 is a valid successor of SC1: 

        if keyspace of S(m) is included in (split) or overlapped with <br>
        (partially included - split/merge and then merge/split) S(n), 
	
	    verify:  SC1.S(n) < SC2.S(m)  // (`creationEpoch` or `creationTime` can be used)
	
      if SC1.S(n) and SC2.S(m) are the same segment  // (same key range)

        goto a) 
	

#### Precondition:
* key space for each stream should be defined and can be visited - consistency / overlap
* key space for each segment in a stream should be available     - consistency / overlap
* for checking the data `order` in a segment / stream cut, need access to predecessor of the current short cut. 

#### potential: 
* for huge amount stream cut validation, these operations could be a potential bottle-neck. - many checking items. possibly only check-on-use?

