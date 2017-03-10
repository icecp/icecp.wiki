### Design Principles

First, several design principles:

1. Channels must handle multiple concurrent publishers and subscribers
2. Users should be able to publish() and subscribe() from the same channel
   reference; this means that a subscriber should see a message published locally
3. Users should have the ability to listen on just the specified channel (e.g.
   /a but not /a/b and /a/b/c) or on the channel and any sub-channels (e.g. /a
   and /a/b and /a/b/c) 
4. Since the channel naming structure is important for routing in certain
   implementations (e.g. NDN) the channel name should be hierarchical and
   unique (e.g. a URI like ndn:/a/b/c)
5. Users should be able to choose how to subscribe (e.g. pull) to a channel; in
   other words, since the architecture is pull-based, they may want to pull at
   a configurable rate (streaming), pull only the latest published message
   (ephemeral), or choose to be notified of new messages to retrieved
   (notification).
6. Publishers should be able to determine their messages' time-to-live. They
   (possibly) may need to define different TTLs for the network packets (e.g.
   NDN) and the locally-stored published messages. This raises the issue of
   closing channels; how will a publisher know when to close? Since this is
   application-specific, the channel must inform the user of various events (e.g.
   requests received, messages sent, etc.) so that the user can choose when to
   close the channel. 

### Opening and Closing Channels

 - use try-with-resources (http://docs.oracle.com/javase/7/docs/technotes/guides/language/try-with-resources.html); `Channel`s are auto-closeable.
 - when closing an NDN channel, note that the final close is delayed; they will stay silently open to respond to incoming requests for the persistence period

### Persistence

 - messages disappear after persistence expires
 - need to clarify: will the latest always be there if the channel remains open?

### Naming

 - if two publishers use the same name... then what?
 - use `deap://` scheme
