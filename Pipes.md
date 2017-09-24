IOtask pipes (not to be confused with the Unix concept of a pipe) are unidirectional, process-local FIFO IOs. Whatever is
written to a pipe can then be read from it in the same order. Pipes come in three forms: `stream_pipe`, `packet_pipe`, and
`object_pipe<>`.

```c++
#include <iotask/pipe.hpp>


using namespace iotask;


class stream_pipe : public stream_io
{
    public:
        explicit stream_pipe
        (
            std::size_t capacity = /* unspecified */
        );


        stream_pipe
        (
            const stream_pipe& other
        ) = delete;


        stream_pipe
        (
            stream_pipe&& other
        );


        event readable_event () final override;
        event writable_event () final override;
        void  shutdown       ();


        std::size_t read
        (
            void*       buffer,
            std::size_t bytes
        ) final override;


        std::size_t write
        (
            const void* buffer,
            std::size_t bytes
        ) final override;
};


class packet_pipe : public packet_io
{
    public:
        explicit packet_pipe
        (
            std::size_t maximum_length,
            std::size_t capacity = /* unspecified */
        );


        packet_pipe
        (
            const packet_pipe& other
        ) = delete;


        packet_pipe
        (
            packet_pipe&& other
        );


        event       readable_event         () final override;
        event       writable_event         () final override;
        std::size_t get_safe_packet_length () const noexcept final override;
        void        shutdown               ();


    private:
        optional<std::size_t> receive
        (
            void*       buffer,
            std::size_t buffer_size
        ) final override;


        optional<std::size_t> send
        (
            const void* buffer,
            std::size_t bytes
        ) final override;
};


template<typename Type>
class object_pipe : public io_base
{
    public:
        explicit object_pipe
        (
            std::size_t capacity = /* unspecified */
        );


        object_pipe
        (
            const object_pipe& other
        ) = delete;


        object_pipe
        (
            object_pipe&& other
        );


        event readable_event () final override;
        event writable_event () final override;
        void  shutdown       ();


        optional<Type> receive();


        template<typename ArgumentType>
        bool send
        (
            ArgumentType&& argument
        );
};
```

Regarding all pipes:

  - All pipes define a constant, known as its element size, based on the kind of pipe. All elements in a pipe have this size.

  - All pipes have a constructor which takes an optional parameter `capacity`. This parameter specifies the maximum
    number of elements which the pipe may hold at once, and is directly proportional to the pipe's dynamic memory usage, which 
    is at least the capacity times the element size. It must be greater than zero. If not given, the library uses a sane, 
    unspecified default value. Attempts to write to a full pipe will immediately fail.

  - For a given pipe, its `readable_event()` will be triggered so long as there's data to be read from it (unless `shutdonw()`
    has been called; see below), and its `writable_event()` will be triggered so long as it isn't full.

  - The `shutdown()` method causes the `readable_event()` to be permanently triggered, such that when the pipe becomes empty,
    it is still reported as "readable", even though any attempt to read from it will fail. This is intended as a mechanism to 
    inform a reader that no more data will be sent through the pipe. Write operations can still be successfully performed 
    after a `shutdown()`, but this behavior is unstable and will be likely removed in future releases.

`stream_pipe` implements byte stream-oriented pipes.

  - The element size is constantly `1` (`sizeof( char )`).

`packet_pipe` implements datagram-oriented pipes.

  - The maximum datagram length the pipe will accept is defined by the `maximum_length` constructor parameter.

  - The element size is the maximum datagram length.

  - `get_safe_packet_length()` returns the maximum datagram length.

`object_pipe<>` implements object-oriented pipes.

  - The element size is `sizeof( Type )`.

  - `receive()` attempts to read an object from the pipe, returning it if successful and `none()` otherwise.

  - `send()` attempts to emplace an object on the pipe through perfect forwarding, returning whether the element could
    be inserted or not.
