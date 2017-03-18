## Goal

Build a Hoodie index using HFile (or Voldemort's RO File Format). 
 - Index should support all commit/rollback semantics that Hoodie does (BloomIndex accomplishes this trivially) 
 - Global lookup i.e even though the `hoodieKey` provided has both a recordKey and partitionPath, the lookup/update happens purely on recordKey 
 - Is reasonably fast & can handle billions of keys 

## Basic Idea 

`HFile` should provide an persistent hashmap for free. We store a mapping from `recordKey` => `fileId`

### tagLocation 
--------------------------     --------------------------------    --------------------------------
|Input RDD[HoodieRecord] |  => |Hash by recordKey into buckets| => | Lookup HFiles in each bucket | => insert or update 
--------------------------     --------------------------------    --------------------------------

### updateLocation 


### rollbackCommit 





## Open questions 

 - 
 - 
