```c++
#include <iotask/channel.hpp>


using namespace iotask;


template<class Allocator>
class basic_stream_channel
{
    public:
        using io_type = /* unspecified */;


        basic_stream_channel
        (
            basic_stream_pipe<Allocator> upper_pipe,
            basic_stream_pipe<Allocator> lower_pipe
        ) noexcept;


        template<typename... ParameterTypes>
        explicit basic_stream_channel
        (
            ParameterTypes&&... parameters
        );


        basic_stream_channel
        (
            const basic_stream_channel& other
        ) = delete;


        basic_stream_channel
        (
            basic_stream_channel&& other
        ) noexcept;


        basic_stream_channel& operator=
        (
            const basic_stream_channel& other
        ) = delete;


        basic_stream_channel& operator=
        (
            basic_stream_channel&& other
        ) noexcept;


        io_type& left  () noexcept;
        io_type& right () noexcept;
};


using stream_channel = basic_stream_channel</* unspecified */>;


template<class Allocator>
class basic_packet_channel
{
    public:
        using io_type = /* unspecified */;


        basic_packet_channel
        (
            basic_packet_pipe<Allocator> upper_pipe,
            basic_packet_pipe<Allocator> lower_pipe
        ) noexcept;


        template<typename... ParameterTypes>
        explicit basic_packet_channel
        (
            ParameterTypes&&... parameters
        );


        basic_packet_channel
        (
            const basic_packet_channel& other
        ) = delete;


        basic_packet_channel
        (
            basic_packet_channel&& other
        ) noexcept;


        basic_packet_channel& operator=
        (
            const basic_packet_channel& other
        ) = delete;


        basic_packet_channel& operator=
        (
            basic_packet_channel&& other
        ) noexcept;


        io_type& left  () noexcept;
        io_type& right () noexcept;
};


using packet_channel = basic_packet_pipe</* unspecified */>;


template<typename Type, class Allocator = /* unspecified */>
class object_channel
{
    public:
        using io_type = /* unspecified */;


        object_channel
        (
            object_pipe<Type, Allocator> upper_pipe,
            object_pipe<Type, Allocator> lower_pipe
        );


        template<typename... ParameterTypes>
        explicit object_channel
        (
            ParameterTypes&&... parameters
        );


        object_channel
        (
            const object_channel& other
        ) = delete;


        object_channel
        (
            object_channel&& other
        ) noexcept;


        object_channel& operator=
        (
            const object_channel& other
        ) = delete;


        object_channel& operator=
        (
            object_channel&& other
        ) noexcept;


        io_type& left  () noexcept;
        io_type& right () noexcept;
};


namespace lockless
{
    template<class Allocator>
    class basic_stream_channel;


    using stream_pipe = basic_stream_pipe</* unspecified */>;


    template<class Allocator>
    class basic_packet_channel;


    using packet_pipe = basic_packet_pipe</* unspecified */>;


    template<typename Type, class Allocator = /* unspecified */>
    class object_channel;
}
```

---------------------

### Overview ###

Channels are bidirectional analogues of [[pipes|Pipes]]. A channel is not an IO
per se. Instead, it can be used through a pair of viewpoints which are themselves
IOs, namely its left and right sides. Internally, channels are composed of a pair
of pipes: an upper and a lower pipe. The left side reads from the upper pipe and
writes to the lower pipe, while the right side reads from the lower pipe and
writes to the upper pipe. This way, both sides can bilaterally communicate. There
exists a corresponding channel kind for each pipe kind, namely `stream_channel`,
`pipe_channel`, and `object_channel<>`.

All channels present the following semantics:

  - **`io_type`** designates a proxy class whose instances constitute channel
    sides. These proxies have interfaces identical to those of their
    corresponding pipe kind.

  - The **constructor** which takes two pipes move-constructs its upper and
    lower pipes from those.

  - The templated **constructor** constructs each of its pipes by
    direct-initialisation with perfect-forwarding of the provided arguments.
	This is also the default constructor.

  - **`left()`** returns a reference to the left side proxy.

  - **`right()`** returns a reference to the right side proxy.

--------------------

### Concurrency ###

All channels defined in `namespace iotask` use the user-specified
[[synchronization mechanism|Concurrency]]. All channels defined in
`namespace iotask::lockless` have an identical interface to their locking
counterparts, but are thread-unsafe.

