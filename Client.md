#Metadata
The RVM client needs to keep track of a few different pieces of metadata.
* List of blocks
  * Needed for recovery to keep track of what needs to be recovered
* Local Addr -> Tag
  * Needed for normal execution to keep track of what to update during a transaction
* Tag -> Local Addr
  * Needed for recovery to remap blocks

#Data Structures
For ease of management, a single block is reserved internally to hold the block table. In the initial implementation this will be fixed at the page size which limits the total number of recoverable blocks that can be allocated. The block table contains a list of blockIDs and their corresponding local address.

#Limitations
In this first implementation, we cut quite a few corners. Here is a list of all the limitations that aren't theoretically necessary:
* Bounded number of allocations - The block table is allocated from a single page. You can therefor only allocate a few thousand blocks. A better solution would look more like inodes in a filesystem.
* Max allocation size - The system can't allocate more than 1 page at a time right now. This means that rvm_alloc() can't accept sizes greater than 4k. A better solution involves implementing a real memory allocator.
* Allocation overheads - The system currently allocates an entire page per rvm_alloc() call. Obviously this is hugely wasteful. A better solution involves writing a more general memory allocator.
* No Pointers - We don't have a solution for mapping recoverable blocks to their original address after a failure. This means that pointers will no longer be valid. A better solution would probably be to modify the loader to pre-allocate regions for recoverable memory.
* There's no good way to recover the structure of your allocations after a failure. rvm_rec() sort of works (see open issues). A better solution may be to have a void* that the user can fill in that's recoverable. This will only work once pointers work.

#Example
The API is described in the doxygen documentation. Below is an example of how to use it:

    #include "rvm.h"

    int main()
    {
    rvm_opt_t opt;
    opt.stuff = things;
    ...
    
    rvm_cfg_t *cfg = rvm_configure(opt);
    if(cfg == NULL) 
        //deal with the error in errno
    
    ... //do program setup
    
    //You can allocate outside a txn so long as you don't modify
    int *safe_arr0 = rvm_alloc(cfg, ARR_SIZE*sizeof(int));
    if(safe_arr0 == NULL)
        //deal with the error in errno 
    
    rvm_txid_t txid = rvm_txn_begin(cfg);
    if(txid < 0)
        //deal with the error in errno
     
    int *safe_arr1 = rvm_alloc(cfg, ARR_SIZE*sizeof(int));
    if(safe_arr1 == NULL)
         //deal with the error in errno 

    //Foo doesn't know about rvm
    foo(safe_arr0, safe_arr1);
    
    if(!rvm_txn_commit(cfg, txid))
        //deal with error in errno
    }