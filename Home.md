#Introduction
As the number of nodes in distributed systems increases, failures become the rule, not the exception. Because of this, it is important to be able to recover from crashes quickly.  In addition, the application should not be made significantly more complicated by the addition of recovery code.

While it would be overly ambitious to try and solve this entire goal, we propose a tool that could simplify such a solution. The FireBox warehouse-scale computer (an ASPIRE lab project) will have a central pool of universally accessible DRAM and non-volatile memory. We propose using this memory to implement a form of lightweight recoverable virtual memory (originally proposed by Satyanarayanan et. al.\[1\]). This would enable atomic and durable transactions over in-memory structures without explicit serialization/deserialization. Currently there is no FireBox hardware to experiment with, but we do have an infiniband based cluster (Firebox-0), so we propose the use of RDMA over infiniband instead.

[[Evaluation]]

# TODO
* Howie
  * make microbenchmarks
  * make dgemv stable
  * Make block table bigger
* Nathan
  * Fix bugs in rvm_better_malloc and merge (DONE)
  * Manual serialization
    * dgemv (DONE)
    * genome
  * Everything but evaluation for poster (DONE)
* Joao
  * Merge rmem overhaul
  * RAMCloud backend
  * HW3 port

#Client
[[(main page)|Client]]

The client-side of RVM provides the user-facing API and ships changes to the server.

#Server
[[(main page)|Server]]

The server will be responsible for receiving changes from the client. It is essentially a block-store that provides transactions over sets of blocks.

#Random Ideas
This section has random "quick write this down before I forget" ideas. These probably aren't fully fleshed out but are worth thinking about a little more.

* Notes/Ideas from Mojim
  * Cache flush on intel can take 450us, this is comparable to sending stuff out RDMA. Mojim over RDMA (vs to NVM) is actually a little faster.
  * Mojim offers a mode where the remote node stores a redo log in memory but stores the "real" data on disk. This kind of works because we are a "write-mostly" data store. We could have the server provide only a temp space for a log and then in the background copy stuff out to disk. Recovery is likely to read everything eventually so we can start prefetching as soon as recovery starts (may offset disk/flash latency).
  * Instead of having all shadow copies of data, we can have a circular buffer on the remote node to receive write requests. If the buffer fills up, the client blocks until it can send more (we size the buffer so this is unlikely). The server then does whatever it wants with the blocks. Recovery can't use cached raddrs, instead it always goes by tags, or it just reads from the buffer, or the server sends stuff as messages.
  * It's starting to look like our real contribution here is the ability to store pointers and not mess with mmap and files. Mojim still requires manual ser/des and requires that you keep track of what is and isn't stored. 

# How to Run RAMCloud

1) using the bits zookeeper script do python zookeeper.py start
2) 
