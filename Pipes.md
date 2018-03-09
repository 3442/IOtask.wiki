### Synopsis ###

```c++
#include <iotask/pipe.hpp>


using namespace iotask;


template<class Allocator>
class basic_stream_pipe : public stream_io
{
    public:
        explicit basic_stream_pipe
        (
            std::size_t capacity = /* unspecified */
        );


        basic_stream_pipe
        (
            const basic_stream_pipe& other
        ) = delete;


        basic_stream_pipe
        (
            basic_stream_pipe&& other
        ) noexcept;


        basic_stream_pipe& operator=
        (
            const basic_stream_pipe& other
        ) = delete;


        basic_stream_pipe& operator=
        (
            basic_stream_pipe&& other
        ) noexcept;


        event readable_event () final override;
        event writable_event () final override;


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


        std::size_t peek
        (
            void*       buffer,
            std::size_t bytes
        ) const noexcept;


        std::size_t unwrite
        (
            std::size_t bytes
        );


        void shutdown ();
        bool is_full  () const noexcept;
        bool is_empty () const noexcept;
};


using stream_pipe = basic_stream_pipe</* unspecified */>;


template<class Allocator>
class basic_packet_pipe : public packet_io
{
    public:
        explicit basic_packet_pipe
        (
            std::size_t maximum_length,
            std::size_t capacity = /* unspecified */
        );


        basic_packet_pipe
        (
            const basic_packet_pipe& other
        ) = delete;


        basic_packet_pipe
        (
            basic_packet_pipe&& other
        ) noexcept;


        basic_packet_pipe& operator=
        (
            const basic_packet_pipe& other
        ) = delete;


        basic_packet_pipe& operator=
        (
            basic_packet_pipe&& other
        ) noexcept;


        event       readable_event         () final override;
        event       writable_event         () final override;
        std::size_t get_safe_packet_length () const noexcept final override;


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


        optional<std::size_t> peek
        (
            void*       buffer,
            std::size_t buffer_size
        ) final override;


        void shutdown ();
        bool unsend   ();
        bool drop     ();
        bool is_full  () const noexcept;
        bool is_empty () const noexcept;
};


using packet_pipe = basic_packet_pipe</* unspecified */>;


template<typename Type, class Allocator = /* unspecified */>
class object_pipe : public object_io<Type>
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
        ) noexcept;


        object_pipe& operator=
        (
            const object_pipe& other
        ) = delete;


        object_pipe& operator=
        (
            object_pipe&& other
        ) noexcept;


        event readable_event () final override;
        event writable_event () final override;


        optional<Type> get() final override;


        bool put
        (
            Type object
        ) final override;


        void shutdown ();
        bool unput    ();


        template<typename... ArgumentTypes>
        Type* emplace
        (
            ArgumentTypes&&... arguments
        );


        bool is_full  () const noexcept;
        boll is_empty () const noexcept;
};


namespace locklesss
{
    template<class Allocator>
    class basic_stream_pipe;


    using stream_pipe = basic_stream_pipe</* unspecified */>;


    template<class Allocator>
    class basic_packet_pipe;


    using packet_pipe = basic_packet_pipe</* unspecified */>;


    template<typename Type, class Allocator = /* unspecified */>
    class object_pipe;
}
```

--------------------

### Overview ###

IOtask pipes (not to be confused with the Unix concept of a pipe) are
unidirectional FIFO IOs. Whatever is inserted into a pipe can then be retrieved
from it in the same order. There are three kinds of pipes, corresponding to the
three basic IO kinds: `stream_pipe`, `packet_pipe`, and `object_pipe<>`. A pipe
is made up of a [[ring buffer|Buffers]] and a pair of [[notifiers|Notifiers]]
to signal readability and writability.

All pipes present the following common semantics:

  - A pipe has a related element type based on its IO kind. Its ring buffer's
    capacity is always a multiple of this type's size. Whenever a pipe constructor
    takes an optional capacity, this later value is multiplied by the aforementioned
    type's size to obtain the actual capacity.

  - A pipe is empty when its buffer is empty, and full when its buffer is full.
    These conditions can be checked using the **`is_empty()`** and **`is_full()`**
    functions found in each pipe class.

  - Putting one element into a pipe always succeeds if it isn't full. Retrieving
    one element from a pipe always succeeds if it isn't empty. These operations
    might complete partially (e.g: `stream_write::write()` returns less than the
    attempted byte count but not zero) if the internal ring buffer wraps around.
    Thus, the operation may then be retried with the remaining elements.

  - Output operations can be undone with a pipe kind-specific function. Like
    output operations, these may complete paritally on buffer wrap-around.

  - The **`shutdown()`** functions cause the pipe to notify its internal
    readability notifier once more than needed. As a result, once the pipe
    becomes empty, `readable_event()` will be permanently triggered, even though
    read operations would fail, thus invoking the IO end-of-input protocol and
    informing any reading peer that no further information will be sent.

--------------------

### Concurrency ###

All pipes defined in `namespace iotask` use the user-specified
[[synchronization mechanism|Concurrency]]. All pipes defined in
`namespace iotask::lockless` have an identical interface to their locking
counterparts, but are thread-unsafe.

--------------------

### Class template `basic_stream_pipe<>` ###

Bytes are the elements of stream pipes. Any well-behaving allocator can be used
with them since there are no aligning requirements.

  - The **`stream_pipe()`** constructor optionally takes an argument specifying
    its capacity, measured in bytes.

  - **`read()`** attempts to copy up to `bytes` bytes from the internal ring
    buffer into `buffer` and remove those bytes from the pipe. The number of
    successfully read bytes is returned. This value might be less than `bytes`
    if the pipe is emptied during the read operation or a wrap-around occurs.

  - **`write()`** attempts to copy up to `bytes` bytes from `buffer` into the
    internal ring buffer. The number of successfully written bytes is returned.
    This value might be less than `bytes` if the pipe becomes full during the
    write operation or a wrap-around occurs.

  - **`peek()`** behaves identically to `read()`, except that the bytes are copied
    but not removed from the pipe. Thus, the same bytes can later be peeked
    again or read.

  - **`unwrite()`** is `basic_stream_pipe`'s output undoing function. It attempts to
    unwrite up to `bytes` bytes from the pipe, returning the number of bytes
    successfully unwritten.

--------------------

### Class template `basic_packet_pipe<>` ###

Packet pipes are designed to handle packets up to a user-specified length. The
element type of a packet pipe whose maximum packet length was specified as
`MaximumLength` is semantically equivalent to the following:

```c++
struct packet_pipe_element
{
    std::size_t  length;
    std::uint8_t data[ MaximumLength ];
};
```

The hypothetical `length` member is only obtained using the internal buffer's
`read()`, `write()`, and `peek()` functions, eliminating any alignment
requirements. Thus, any well-behaved allocator can be used with packet pipes.

  - The **`packet_pipe()`** constructor's first argument is mandatory, and
    specifies the maximum packet length that this pipe will manage. Its
    optional second argument is the pipe's capacity, measured as the number
    of maximum-length packets that might simultaneously fit in the pipe.

  - **`get_safe_packet_length()`** returns the maximum packet length specified at
    construction time.

  - **`receive()`** attempts to extract a packet from the pipe and write it to the
    provided buffer, writing no more than `buffer_size` bytes. The actual packet
    length is returned, and the packet is truncated if this value is greater
    than `buffer_size`. If the pipe is empty, `none()` is returned.

  - **`send()`** attempts to insert a packet into the pipe from the provided
    buffer, reading no more than `bytes` bytes. The length of the written packet
    is returned. The packet is truncated if `bytes > get_safe_packet_length()`.
    If the pipe is full, `none()` is returned.

  - **`peek()`** behaves identical to `receive()`, but doesn't remove the packet
    from the pipe afterwards.

  - **`unsend()`** is `basic_packet_pipe`'s output undoing function. It attempts to
    remove the latest sent packet from the pipe, returning whether it
    succeeded. This operation might fail only if the pipe is empty.

  - **`drop()`** eliminates a packet from the pipe that would otherwise have been
    retrieved with *`receive()`*. This function returns whether the operation
    succeeds. It might fail only if the pipe is empty.

--------------------

### Class template `object_pipe<>` ###

`Type`, the first template argument, is the element type. `Type` must be
copy-constructible and/or move-constructible. Any user-specified allocator must
provide memory properly aligned for `Type` (the default one fulfills this).

  - The **`object_pipe()`** constructor optionally takes an argument specifying
    its capacity, measured as a number of `Type`s.

  - **`get()`** attempts to extract an object from the pipe by moving from the
    stored object (or copying from if move-semantics aren't supported) into
    a temporary, destroying the stored object, and finally returning the
    temporary. If the pipe is empty, `none()` is returned.

  - **`put()`** attempts to insert an object into the pipe by moving from the
    provided argument (or copying from if move-semantics aren't supported)
    directly into uninitialized memory in the internal buffer. Returns true if
    the operation succeeds or false if the pipe is full.

  - **`unput()`** is `object_pipe`'s output undoing function. It attempts to
    destroy and remove the latest put object in the pipe. Returns true if
    successful or false if the pipe is empty.

  - **`emplace()`** does the same as `put()`, but constructs the stored object
    through perfect forwarding. Returns a pointer to the newly-constructed
    object if successful or false if the pipe is full.

