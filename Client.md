#Metadata
The RVM client needs to keep track of a few different pieces of metadata.
* List of blocks
** Needed for recovery to keep track of what needs to be recovered
* Local Addr -> Tag
** Needed for normal execution to keep track of what to update during a transaction
* Tag -> Local Addr
** Needed for recovery to remap blocks

#Data Structures
For ease of management, a single block is reserved internally to hold the block table. In the initial implementation this will be fixed at the page size which limits the total number of recoverable blocks that can be allocated. The block table contains a list of blockIDs and their corresponding local address.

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