#Microbenchmarks
* Commit Time
  * By time vs data size
* Recovery Time
  * time vs data size

#Macrobenchmarks
##GEMV
###RVM
State struct has vector and iteration number. Commit state struct after every iteration. In all likelihood, the entire state changes every iteration.

###BLCR
This is not a good scenario for BLCR. The vast majority of memory is trivially reconstructed (it's a constant matrix) and only a small amount actually changes (the vector).

###File
This is a best-case scenario for file. The entire state is likely to change (so RVM's dynamic detection doesn't help) and the state is trivial to serialize (no pointers, just a simple array of doubles). Atomicity is attained by writing a tmp file, and then atomically renaming it to the final file (Posix guarantees this).

##HW3
###RVM
* Build: Commit after every nth kmer (n is tuneable)
* Probe: Commit after every contig or after every nth kmer added to a contig
This is very tuneable, how frequent we checkpoint, where we checkpoint. A state struct will have the phase (build vs probe) and then a phase-specific state struct (where in the file for build, where in the start-list for probe).

###Manual Serialization
####Option 1: RAMCloud
Store kmers as values in RAMCloud (RAMCloud is the hashtable). Start list will also need to be explicitly stored. Atomicity is atained through a state struct with similar info to RVM approach. State struct is updated atomically after the action was performed, the worst that can happen is that we re-do some work. Example: insert 5th kmer into HT, then update state to say 5th was performed, if we fail between insert and state update we redo 5th insert. This will only work so long as every operation is idempotent (is this true?). 

Other problems:
* We only really have one copy now (the RAMCloud server), we need a local copy as well to have the same semantics as RVM.
* Probe should not go over the NW to read HT (although that may be how real-world applications might work). Ideally probe would read from local HT in normal case, read from NW in recovery case.

####Option 2: File
HT wouldn't be too hard to serialize (tedious but doable). Start list would be slightly more complicated (it's a dynamically allocated linked list). Probe can pre-allocate space for each contig (wasteful but that's how the example code already works), so that can be serialized easily enough.

Problems:
* How to do incremental checkpointing (like after every kmer)? The obvious approach would overwrite the file at every commit (overwrite huge HT just for 1 value).
  * Idea: Use mmap for the file (OS may use virt-mem tricks to only write changed pages). The problem is I don't know how to do this atomically.
* If we can't do incremental checkpointing, we at least want to keep build and probe state in separate files to avoid checkpointing the same HT over and over during probe. This means we now have multiple files floating around.

####Option 3: DBMS
A DB that supports multiple updates atomically could be used. If it's backed with a RAM disk or NFS to RAM disk then it would have similar semantics to RVM (local copy in-memory on local node, safe backup somewhere else). What the schema looked like would depend on the DB.

Problems:
* Performance could be really bad
* DB provides more than we need (we aren't ACID so not really fair comparison)
* Would need to design schema!

##Experiments
  * Runtime vs failure frequency (clock stops on failure, restarts after we restart, measure total runtime)
  * Frequency of checkpointing vs runtime (w/ no failures)

#Competitors
* RAMCloud (w/ rvm)
  * Just evaluates our backend (not client rvm code)
  * Performance
* Manual Serialization (use a serialization library like protocol buffers?)
  * To a DB?
  * To a file (ramdisk)?
  * Comparison
    * Performance
    * Complication, lines of code, #bugs, etc..
* BCLR
  * Need to synchronize checkpoint frequency
    * Could time rvm checkpoints and tune bclr to do the average
    * Could checkpoint ourselves using bclr whenver rvm would (use system() interface)
  * Comparisons
    * Semantics are different (bclr just to file, we're to another node)
    * Performance (especially to disk but even to ramfs)
