#Microbenchmarks
* Commit Time
  * By time vs data size
* Recovery Time
  * time vs data size

#Macrobenchmarks
* GEMV
* HW3
* Experiments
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
