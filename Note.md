# Note

## Memory Consumption

### Socket connections

It seems like each socket connection requires 2.5KB of jerry heap.

* 100KB heap limit - OUT_OF_MEMORY after 25 socket connections.
*  75KB heap limit - OUT_OF_MEMORY after 5 socket connections.

### HTTP Server

Testing with "Hello IoT.js" http server. (10/12/2015)

* 70KB heap limit - OUT_OF_MEMORY from start.
* 75KB heap limit - OUT_OF_MEMORY from first request.
* 80KB heap limit - OUT_OF_MEMORY from third request.
* 85KB heap limit - going well.

We can make the situation better
* 80KB heap limit without LCACHE - going well.
* 80KB heap limit without socket timer - going well. 