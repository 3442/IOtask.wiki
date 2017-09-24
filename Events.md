Event objects are black boxes which describe platform-dependent occurences. An event is said to have been triggered when said 
occurence happen, and by convention will remain triggered until acknowledged in an event-specific manner. Most interactions 
with event objects occur by means of other interfaces, such as the [[event inspection|Event inspection]] and 
[[reactor||Reactors]] facilities.

```c++
#include <iotask/event.hpp>


using namespace iotask;


class event
{
    public:
        event
        (
            const event& other
        );
};


event ipso_facto();
```

`ipso_facto()` (read: Schrödinger's event) returns an special event object. Once this event is inspected, it is atomically 
triggered by that same act. As such, it always appears to be triggered when inspected. In practice, this is just a special
placeholder which causes several of the library's interfaces to behave in different ways. For example, the event inspection
facilities return positive immediately to ipso facto events, and the suspending of a task until an ipso facto event occurs
in a scheduler results in the task being executed "as soon as possible" (being put in the runnable queue). This definition
also accounts for the fact that reactors ignore these events, since they don't inspect them to begin with.
