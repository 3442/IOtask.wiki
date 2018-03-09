### Synopsis ###

```c++
#include <iotask/notifier.hpp>


using namespace iotask;


class notifier
{
    public:
        notifier();


        notifier
        (
            const notifier& other
        ) = delete;


        notifier
        (
            notifier&& other
        ) noexcept;


        notifier& operator=
        (
            const notifier& other
        ) = delete;


        notifier& operator=
        (
            notifier&& other
        ) noexcept;


        void notify
        (
            unsigned times = 1
        );


        void acknowledge
        (
            unsigned times = 1
        );


        event notification_event();
};


namespace lockless
{
    class notifier;
}
```

--------------------

### Class `notifier` ###

Notifiers are user-controlled event triggerers. As such, they allow the users to
define events of their own. Notifiers mantain an internal counter. Member functions
can be used to manipulate this counter. A notifier will be triggered at any given
point if and only if its counter is greater than zero.

  - The default **`notifier()`** constructor initializes the internal counter to
    zero.

  - **`notify()`** increments the internal counter by `times`. If the counter
    was previously zero and is non-zero afterwards, `notification_event()`
    becomes triggered.

  - **`acknowledge()`** decrements the internal counter by `times`. If the
    counter was previously non-zero and is zero afterwards,
    `notification_event()` ceases to be triggered. The behavior is undefined if
    `times` is greater than the current counter value.

  - **`notification_event()`** returns an event object corresponding to the
    event managed by this notifier.
--------------------

### Concurrency ###

`iotask::notifier` uses the user-specified [[synchronization mechanism|Concurrency]].
`iotask::lockless::notifier` has an identical interface to the former, but is
thread-unsafe.

