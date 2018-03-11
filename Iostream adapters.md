### Synopsis ###

```c++
#include <iotask/iostream.hpp>


using namespace iotask;


template<typename CharacterType, class CharacterTraits = std::char_traits<CharacterType>>
class basic_streambuf : public std::basic_streambuf<CharacterType, CharacterTraits>
{
    public:
        explicit basic_streambuf
        (
            stream_io& underlying_io
        );


        void bind_to
        (
            stream_io& underlying_io
        ) noexcept;
};


using streambuf = basic_streambuf;


template<typename CharacterType, class CharacterTraits = std::char_traits<CharacterType>>
class basic_istream : public std::basic_istream<CharacterType, CharacterTraits>
{
	public:
		explicit basic_istream
		(
			stream_io& underlying_io
		);


		void bind_to
		(
			stream_io& underlying_io
		) noexcept;
};


using istream = basic_istream<char>;


template<typename CharacterType, class CharacterTraits = std::char_traits<CharacterType>>
class basic_ostream
{
	public:
		explicit basic_istream
		(
			stream_io& underlying_io
		);


		void bind_to
		(
			stream_io& underlying_io
		);
};


using ostream = basic_ostream<char>;


template<typename CharacterType, class CharacterTraits = std::char_traits<CharacterType>>
class basic_iostream : public std::basic_iostream<CharacterType, CharacterTraits>
{
	public:
		explicit basic_istream
		(
			stream_io& underlying_io
		);


		void bind_to
		(
			stream_io& underlying_io
		);
};


using iostream = basic_iostream<char>;
```

--------------------

### Overview ###

These classes provide interoperability between the standard iostream API and
IOtask stream IOs. However, they aren't perfect as a result of the inherent
semantic incompatibilities between both interfaces. Particularly, iostreams are
always blocking by design, whereas a given stream IO might or might not be (but
most of the time isn't). If using these adapters with non-blocking stream IOs,
the user must be careful to avoid exhaustion failures by them during an iostream
operation, since this could cause the iostream layer to think prematurely that
EOF has been reached.

All these classes present the following interface:

  - The **constructor**'s argument specifies the underlying stream IO to use as
    the involved streambuf's associated character sequence.

  - **bind_to()** changes the underlying stream IO to its argument.
