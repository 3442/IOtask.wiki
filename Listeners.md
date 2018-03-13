### Synopsis ###

```c++
#include <iotask/listener.hpp>


using namespace iotask;


template<class... Hierarchy>
class listener
{};


template<class MostKnownDerived, class... Hierarchy>
class listener<MostKnownDerived, Hierarchy...>
: public listener<Hierarchy...>
{
    public:
        template<class... AdditionalTypes>
        using extend_with = listener<AdditionalTypes..., MostKnownDerived, Hierarchy...>;


        virtual event connection_event() noexcept = 0;


        virtual bool has_connection()
        {
            return true;
        }


        template<class AcceptedType>
        std::unique_ptr<AcceptedType> accept_as();
};


template<class ListenerInterface>
class concrete_listener;


template<class MostDerived, class... Hierarchy>
class concrete_listener<listener<MostDerived, Hierarchy...>>
: public listener<MostDerived, Hierarchy...>
{
    public:
        virtual optional<MostDerived> accept() = 0;
};


using io_listener     = listener<io_base>;
using stream_listener = io_listener::extend_with<stream_io>;
using packet_listener = io_listener::extend_with<packet_io>;


template<typename Type>
using object_listener = io_listener::extend_with<object_io<Type>>;
```

--------------------

### Overview ###

A listener is an object that can be a source of other objects. As such, any given
listener is associated with a linear (without multiple inheritance) class hierarchy
whose most derived class is concrete. This model allows to homogeneously handle
listeners of different concrete types through the common base classes in their
hierarchies via polymorphism. A given listener is said to be concrete for a
given type `T` if `T` is the most derived type in the listener's hierarchy.
Otherwise, the listener is abstract for `T`.

For example, `iotask::tcp_listener` is a concrete listener for `iotask::tcp_io`
and can directly accept `tcp_io`s with its `accept()` function. This implies that it
is also an abstract listener for `io_base` and `stream_io`, and can be used to accept
`std::unique_ptr<>`s to these types through `accept_as<>()`.

--------------------

### Class template `listener<>` ###

This is the interface for abstract listeners for a given hierarchy. This
template inherits recursively from instantiations of itself with the same
hierarchy minus the most known derived type, resulting in an intuitive
compatibility between listener interfaces for compatible hierarchies.

  - **`extend_with<>`** is a convenience template for extending this listener's
    hierarchy with further types.

  - **`connection_event()`** returns an event object that is triggered when the
    an object might be potentially accepted.

  - **`has_connection()`** is to `connection_event()` as `io_base::has_input()`
    is to `io_base::readable_event()`. That is, it is used to detect end-of-input
    conditions and spurious triggerings.

  - **`accept_as<>()`** accepts (through polymorphism) an object of the
    underlying concrete listened type, and creates a smart pointer to it for the
    specified superclass. A null pointer is returned if the implementation of
    the underlying `concrete_listener<>`'s `accept()` function returns `none()`.

--------------------

### Class template `concrete_listener<>` ###

This class template seals the given listener hierarchy from further extension,
thus specifying that the aforementioned hierarchy's most derived type will also
be the concrete listened type. Any given listener implementation for a hierarchy
`class... Hierarchy` should inherit from
`concrete_listener<listener<Hierarchy...>>` and implement its `accept()`
function.

  - **`accept()`** should return an accepted concrete object on success, or
    `none()` on exhaustion.

