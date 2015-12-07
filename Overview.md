Meshblu 2.0 makes it easy to implement a [[Protocol Adapter]] quickly and with minimal code. [[Meshblu Core]] contains all database access logic and message routing/queuing.

Meshblu is split into two major functions, [[Jobs|Job]] and [[Message Streaming]].

In order to maximize performance each [[Job]] is placed into a work queue that is managed by the [[Dispatcher]].

![](http://www.websequencediagrams.com/files/render?link=a7iEnIodiw-YHeME4aFe)