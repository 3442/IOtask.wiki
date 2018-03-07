### Synopsis ###

```c++
#include <iotask/event.hpp>


using namespace iotask;


class event
{
    public:
        event
        (
            const event& other
        ) noexcept;


        event& operator=
        (
            const event& other
        ) noexcept;
};


event ipso_facto() noexcept;


event simplify
(
    const event& the_event
) noexcept;


event disjunction
(
    const event& left,
    const event& right
) noexcept;


std::pair<event, event> split
(
    const event& the_disjunction
) noexcept;
```

--------------------

### Overview ###

Event objects are black boxes which describe platform-dependent occurrences,
denominated events. Events happen as a result of some change in state, such as a
TCP socket receiving new data or a [[notifier|Notifiers]] being notified. An event
is said to have been triggered when the aforementioned situation occurs. It will
remain in this state until acknowledged in an event-specific manner. Conceptually,
although not always in implementation, this happens asynchronously. The only way
the application may be made to know of a triggering is through any of the several
kinds of [[inspection|Event inspection]].

There are two kinds of events:

  - Primary events

    These events are indivisible. Any given event is either primary or composed
    of primary events. They must be able to represent, at least, the following:

      - [[Notifier|Notifiers]] notifications.

      - [[Timer|Timers]] timeouts.

      - Readability and writability of [[IP]]-based sockets.

      - The special "ipso facto" mechanism (see the documentation for
        `ipso_facto()` below).

    Based on this information, the user can know with certainity that forming
    disjunctions (discussed below) between any two event objects obtained from
    these sources is always permitted.

  - Event disjunctions

    Disjunctions can be thought of as logical-OR'ings of two primary events. As
    such, when inspected, they will report themselves as triggered when either
    of its components has been triggered. It is not currently possible to make
    disjunctions out of other disjunctions or more than two primary events.

--------------------

### Function `ipso_facto()` ###

Returns an special event object, that, once inspected,  is atomically triggered
by that same act. As such, it always appears to be triggered. In practice, this is
just a special placeholder which causes several of the library's interfaces to
behave in different ways. For example, the [event inspection|Event inspection]
facilities return positive immediately to ipso facto events. Also, attempting to
suspend a [task|Tasks] until an ipso facto event occurs in a [scheduler|Schedulers]
results in the task being executed "as soon as possible" (being put in the runnable
queue).

--------------------

### Function `simplify()` ###

Attempts to simplify its argument. If its argument is a disjunction and any of
the disjunction's components is `ipso_facto()`, returns `ipso_facto()`. Otherwise,
returns its argument unmodified.

--------------------

### Function `disjunction()` ###

Returns an event disjunction composed by the given arguments. If any of those
arguments isn't a primary event, the behavior is undefined.

--------------------

### Function `split()` ###

Decomposes the given disjunction by returning a pair containing its two components.
The behavior is undefined if the given argument isn't a disjunction.
