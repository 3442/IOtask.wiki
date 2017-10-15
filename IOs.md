IOtask defines an extensible family of I/O utilities, known as the IO hierarchy (note the lack of a slash in "IO", in order to 
distinguish the concept from "I/O"). All IOs inherit from `iotask::io_base`.

```c++
#include <iotask/io.hpp>


using namespace iotask;


class io_base
{
    public:
        virtual ~io_base() = 0;


        virtual event readable_event() = 0;
        virtual event writable_event() = 0;
};
```

As such, all IOs have the common property of having defined input and output operations, which can be performed on the 
occurence of `readable_event()` and `writable_event()`, respectively. In what way are such operations performed is defined on 
a per-IO basis. Also, not all IOs need to actually be readable or writable, such as the case of a file IO which as been
opened in read-only or write-only mode. However, all IOs must conceptually have a sense of what input and output operations
constitute for them.

Most IOs don't inherit from `io_base` directly. Instead, three further interfaces are provided for the most common
thematics: `stream_io`, `packet_io`, and `object_io<>`.

```c++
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


class packet_slicing_error : public std::runtime_error;


class packet_io : public io_base
{
    public:
        optional<std::size_t> send_sliced
        (
            const void* buffer,
            std::size_t bytes
        );


        optional<std::size_t> receive_sliced
        (
            void*       buffer,
            std::size_t buffer_size
        );


        bool send_whole
        (
            const void* buffer,
            std::size_t bytes
        );


        optional<std::size_t> receive_whole
        (
            void*       buffer,
            std::size_t buffer_size
        );


        virtual std::size_t get_safe_packet_length() const noexcept = 0;


    private:
        virtual optional<std::size_t> receive
        (
            void*       buffer,
            std::size_t buffer_size
        ) = 0;


        virtual optional<std::size_t> send
        (
            const void* buffer,
            std::size_t bytes
        ) = 0;
};


template<typename Type>
class object_io : public io_base
{
    public:
        virtual optional<Type> receive() = 0;


        virtual bool send
        (
            Type object
        ) = 0;
};
```

`stream_io` is the superclass of all file-like, stream-oriented IOs.

  - `read()` attempts to read no more than `bytes` bytes to `buffer` and returns the number of bytes actually read.

  - `write()` attempts to write no more than `bytes` bytes from `buffer` and returns the number of bytes actually written.

`packet_io` is the common superclass for variable-length binary message (datagram) oriented IOs.

  - `send_sliced()` attempts to send a datagram. If it succeeds, returns the number of bytes sent (which may be lesser than 
    `bytes` if the packet was sliced). Otherwise, returns `none()`.

  - `receive_sliced()` receives a datagram and returns the number of bytes in it (which may be larger than `buffer_size` if it was 
    sliced) or `none()` if nothing was received (note that this is distinct from a zero-length datagram).

  - `send_whole()` and `receive_whole()` are like their sliced counterparts, except that they throw a `packet_slicing_error` 
    if a packet is sliced while being sent (packet is too large) or received (buffer is too small).

  - `get_safe_packet_length()` returns the maximum datagram length which is guaranteed to not be sliced on output.

  - Private virtuals `send()` and `receive()` implement their respective operations. Their semantics and usage must be the same
    as for `send_sliced()` and `receive_sliced()`.

`stream_io<T>` is the superclass of all sequential IOs with an element type of `T`.

  - `receive()` attempts to obtain an object and returns it, if successful, or `none()` otherwise.

  - `send()` attempts to put an object and returns whether the operation succeeded.
