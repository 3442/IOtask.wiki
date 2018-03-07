### Synopsis ###

```c++
#include <iotask/io.hpp>


using namespace iotask;


class iotask::io_base
{
    public:
        virtual ~io_base() = 0;


        virtual event readable_event () = 0;
        virtual event writable_event () = 0;


        virtual bool has_input()
        {
            return true;
        }
};


class stream_io : public io_base
{
    public:
        virtual std::size_t read
        (
            void*       buffer,
            std::size_t bytes
        ) = 0;


        virtual std::size_t write
        (
            const void* buffer,
            std::size_t bytes
        ) = 0;
};


class packet_io : public io_base
{
    public:
        virtual std::size_t get_safe_packet_length() const noexcept = 0;


        virtual optional<std::size_t> receive
        (
            void*       buffer,
            std::size_t buffer_size
        ) = 0;


        virtual optional<std::size_t> send
        (
            const void* packet,
            std::size_t size
        ) = 0;
};


template<typename Type>
class object_io : public io_base
{
    public:
        virtual optional<Type> get() = 0;


        virtual bool put
        (
            Type object
        ) = 0;
};
```

--------------------

### Overview ###

All IOtask objects which have a proper notion of input and output are
collectively known as IOs (note the lack of a slash to differentiate the concept
from "I/O"), forming a class hierarchy. The common base of all IOs is
`iotask::io_base`. `io_base`'s interface deals only with the occurrence, success,
failure, and termination of I/O operation. It defines per se no way for performing
them. However, all IOs must comply to some basic semantics which cannot be enforced
by the language. Particularly:

  - An IO is conceptually composed by two abstract flows or streams of some kind:
    one for input and the other for output.

  - Both of an IO's conceptual flows must be symmetrical and complementary, that
    is, they must be of the same kind but work in opposite directions.

  - The flows must define a related data unit. All member functions which perform
    I/O must take and receive just enough data to represent one or more of these
    units.

  - The previously mentioned data units are atomic and are the IO's quantums.
    Thus, both input and output shall be able to be performed, after any preliminary
    precondition checking, by single function calls.

  - All I/O operations on IOs are non-blocking unless otherwise stated.

  - As a consequence of the previous point, IOs must differentiate between two
    kinds of failure for I/O operations: exhaustion failures and exceptional
    failures. The former must be indicated without throwing any exceptions by means
    of the causating function's return value (such as by returning an empty optional)
    and indicates that the request could not be satisfied at the moment. Any other
    kind of failure is considered exceptional and must result in an exception being
    thrown.

  - The input flow might define the notion of an end-of-input condition, whose protocol
    is described below, by which which the IO object states that no further input
    request from it will succeed under its current state.

Most IOs don't inherit directly from `io_base`. Instead, three further abstract
superclasses which define the most common thematics are provided: `stream_io`,
`packet_io`, and `object_io<>`. These are described later on this page.

--------------------

### Class `io_base` ###

This is the common base of all IOs.

  - **`readable_event()`** and **`writable_event()`** define the [[events|Events]]
    undey which input and output operations are properly defined. Attempting to
    perform any I/O operation without checking for the respective event beforehand
    is supported (for example, in a loop as an optimisation), but care must be
    taken to fallback upon exhaustion since these operations are non-blocking.

  - **`has_input()`** returns whether input is available. If this function returns
    true but an immediate input request results in an exhuastion failure, an
    end-of-input condition occurs.

--------------------

### Class `stream_io` ###

This is the superclass of all file-like IOs. Its data unit is the byte.

  - **`read()`** attempts to read no more than `bytes` bytes to `buffer`. It returns
    the number of successfully read bytes.

  - **`write()`** attempts to write no more than `bytes` bytes from `buffer`. It
    returns the number of bytes successfully written.

Both of these member functions return zero upon exhaustion.

--------------------

### Class `packet_io` ###

The data unit of packet IOs is the packet (a variable-length, delimited,
self-contained binary message).

  - **`get_safe_packet_length()`** returns the maximum datagram length which is guaranteed
    to not be sliced on output. This may be zero if such limit is unknown.

  - **`receive()`** receives a datagram and returns the number of bytes in it (which may be
    larger than `buffer_size` if it was sliced) or `none()` on exhaustion (note that this
    is distinct from receiving a zero-length datagram).

  - **`send()`** attempts to send a datagram. Returns the number of bytes sent (which may
    be lesser than `bytes` if the packet was sliced) if successful, or `none()`
    on exhaustion.

--------------------

### Class template `object_io<>` ###

Packet IOs of `Type` have objects of type `Type` as their data units.

  - **`receive()`** attempts to obtain an object and returns it, if successful, or `none()`
    on exhaustion.

  - **`send()`** attempts to put an object and returns whether the operation succeeded.
