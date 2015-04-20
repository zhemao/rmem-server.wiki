#Introduction
As the number of nodes in distributed systems increases, failures become the rule, not the exception. Because of this, it is important to be able to recover from crashes quickly.  In addition, the application should not be made significantly more complicated by the addition of recovery code.

While it would be overly ambitious to try and solve this entire goal, we propose a tool that could simplify such a solution. The FireBox warehouse-scale computer (an ASPIRE lab project) will have a central pool of universally accessible DRAM and non-volatile memory. We propose using this memory to implement a form of lightweight recoverable virtual memory (originally proposed by Satyanarayanan et. al.\[1\]). This would enable atomic and durable transactions over in-memory structures without explicit serialization/deserialization. Currently there is no FireBox hardware to experiment with, but we do have an infiniband based cluster (Firebox-0), so we propose the use of RDMA over infiniband instead.

#Client
[[(main page)|Client]]

The client-side of RVM provides the user-facing API and ships changes to the server.

#Server
[[(main page)|Server]]

The server will be responsible for receiving changes from the client. It is essentially a block-store that provides transactions over sets of blocks.