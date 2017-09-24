Channels are the bidirectional analogues of pipes. A channel is not an IO per se. Instead, it is divided into a pair of 
viewpoints which are themselves IOs, namely its left and right sides. Internally, channels are composed of a pair of pipes, 
called its upper and lower pipes. The left side reads from the upper pipe and writes to the lower pipe, while the right side 
reads from the lower pipe and writes to the upper pipe. This way, both sides can bilaterally communicate. There exists a 
corresponding channel kind for each pipe kind, namely `stream_channel`, `pipe_channel`, and `object_channel<>`.

```c++
#include <iotask/channel.hpp>


using namespace iotask;


class stream_channel
{
    public:
        using io_type = /* unspecified */;


        stream_channel
        (
            stream_pipe upper_pipe,
            stream_pipe lower_pipe
        );


        template<typename... ParameterTypes>
        explicit stream_channel
        (
            ParameterTypes&&... parameters
        );


        io_type& left  ();
        io_type& right ();
};


class packet_channel
{
    public:
        using io_type = /* unspecified */;


        packet_channel
        (
            packet_pipe upper_pipe,
            packet_pipe lower_pipe
        );


        template<typename... ParameterTypes>
        explicit packet_channel
        (
            ParameterTypes&&... parameters
        );


        io_type& left  ();
        io_type& right ();
};


template<typename Type>
class object_channel
{
    public:
        using io_type = /* unspecified */;


        object_channel
        (
            object_pipe<Type> upper_pipe,
            object_pipe<Type> lower_pipe
        );


        template<typename... ParameterTypes>
        explicit object_channel
        (
            ParameterTypes&&... parameters
        );


        io_type& left  ();
        io_type& right ();
};
```

Regarding all channel kinds:

  - `io_type` designates a proxy class whose instances constitute channel sides. It has an identical interface to that of 
    pipes of the corresponding kind (a `xxx_channel::io_type` has the same public interface as `xxx_pipe`). However, as 
    described above, all input-related operations are associated with one of the internal pipes, and all write- related 
    operations are associated with the other one.

  - The non-template constructor creates a channel with the given upper and lower pipes.

  - The template constructor creates a channel whose pipes are both initialized with the given parameters. For example, if a
    `stream_channel` is default-constructed, its internal pipes will be default-constructed as well; if it's constructed with 
    a single parameter indicating a capacity, both pipes will be constructed with such capacity.

  - `left()` returns the left-side `io_type` proxy.

  - `right()` returns the right-side `io_type` proxy.

Since all channel kinds share the same public interface, there are no particular notes for individual kinds.
