Notifiers are user-controlled event triggerers. As such, they are the basis for extending the event subsystem. Notifiers are 
reasonably cheap. This is necessary, since several parts of the library are implemented in a portable manner by means of
notifiers, such as [[pipes|Pipes]]' `readable_event()` and `writable_event()`. Thus, don't fear to use notifiers when 
appropriate.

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
        );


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
```

- Notifiers mantain an internal count, which is initialized to zero at construction.

- `notify()` atomically increments the internal count by `times`. If the new count is greater than zero, the notification 
  event is triggered.

- `acknowledge()` atomically decrements the internal count by `times`. If the new count becomes zero, the notification event 
  is acknowledged. The behavior is undefined if the decrement causes the internal counter to underflow.

- `notification_event()` returns the notification event.
