### Synopsis ###

```c++
#include <iotask/dns/aaaa.hpp>


using namespace iotask::dns;


class ipv6_address_query : public hostname_query
{
    public:
        using hostname_query::hostname_query;


        const record_type& get_type() const noexcept final override;
};


class ipv6_address_record : public hostname_record
{
    public:
        ipv6_address_record
        (
            hostname      name,
            std::uint32_t time_to_live,
            ipv6_address  address
        ) noexcept;


        const record_type&  get_type    () const noexcept final override;
        const ipv6_address& get_address () const noexcept;
};


using aaaa_query  = ipv6_address_query;
using aaaa_record = ipv6_address_record;


const record_type& aaaa_type() noexcept;
```

--------------------

```c++
#include <iotask/dns/a.hpp>


using namespace iotask::dns;


class ipv4_address_query : public hostname_query
{
    public:
        using hostname_query::hostname_query;


        const record_type& get_type() const noexcept final override;
};


class ipv4_address_record : public hostname_record
{
    public:
        ipv4_address_record
        (
            hostname      name,
            std::uint32_t time_to_live,
            ipv4_address  address
        ) noexcept;


        const record_type&  get_type    () const noexcept final override;
        const ipv4_address& get_address () const noexcept;
};


using a_query  = ipv4_address_query;
using a_record = ipv4_address_record;


const record_type& a_type() noexcept;
```

--------------------

```c++
#include <iotask/dns/any.hpp>


using namespace iotask::dns;


class any_query : public hostname_query
{
    public:
        using hostname_query::hostname_query;


        const record_type& get_type() const noexcept final override;
};


const record_type& any_type() noexcept;
```

--------------------

```c++
#include <iotask/dns/cname.hpp>


using namespace iotask::dns;


class canonical_name_query : public hostname_query
{
    public:
        using hostname_query::hostname_query;


        const record_type& get_type() const noexcept final override;
};


class canonical_name_record : public hostname_to_hostname_record
{
    public:
        using hostname_to_hostname_record::hostname_to_hostname_record;


        const record_type& get_type() const noexcept final override;
};


using cname_query  = canonical_name_query;
using cname_record = canonical_name_record;


const record_type& cname_type() noexcept;
```

--------------------

```c++
#include <iotask/dns/mx.hpp>


using namespace iotask::dns;


class mail_exchange_query : public hostname_query
{
    public:
        using hostname_query::hostname_query;


        const record_type& get_type() const noexcept final override;
};


class mail_exchange_record : public hostname_to_hostname_record
{
    public:
        mail_exchange_record
        (
            hostname      name,
            std::uint32_t time_to_live,
            std::uint32_t priority,
            hostname      pointee
        ) noexcept;


        const record_type&  get_type     () const noexcept final override;
        std::uint16_t       get_priority () const noexcept;
};


using mx_query  = mail_exchange_query;
using mx_record = mail_exchange_record;


const record_type& mx_type() noexcept;
```

--------------------

```c++
#include <iotask/dns/ns.hpp>


using namespace iotask::dns;


class nameserver_query : public hostname_query
{
    public:
        using hostname_query::hostname_query;


        const record_type& get_type() const noexcept final override;
};


class nameserver_record : public hostname_to_hostname_record
{
    public:
        using hostname_to_hostname_record::hostname_to_hostname_record;


        const record_type& get_type() const noexcept final override;
};


using ns_query  = nameserver_query;
using ns_record = nameserver_record;


const record_type& ns_type() noexcept;
```

--------------------

```c++
#include <iotask/dns/ptr.hpp>


using namespace iotask::dns;


class pointer_query : public hostname_query
{
    public:
        using hostname_query::hostname_query;


        const record_type& get_type() const noexcept final override;
};


class pointer_record : public hostname_to_hostname_record
{
    public:
        using hostname_to_hostname_record::hostname_to_hostname_record;


        pointer_record
        (
            const ip_address& address,
            std::uint32_t     time_to_live,
            hostname          pointee
        );


        const record_type& get_type() const noexcept final override;
};


using ptr_query  = pointer_query;
using ptr_record = pointer_record;


const record_type& ptr_type() noexcept;
```

--------------------

```c++
#include <iotask/dns/soa.hpp>


using namespace iotask::dns;


class start_of_authority_query : public hostname_query
{
    public:
        using hostname_query::hostname_query;


        const record_type& get_type() const noexcept final override;
};


class start_of_authority_record : public hostname_record
{
    public:
        start_of_authority_record
        (
            hostname      hostname,
            std::uint32_t time_to_live,
            hostname      master,
            hostname      responsible,
            std::uint32_t serial_number,
            std::uint32_t refresh_time,
            std::uint32_t retry_time,
            std::uint32_t expiry_time,
            std::uint32_t negative_time_to_live
        ) noexcept;


        const record_type& get_type                  () const noexcept final override;
        const hostname&    get_master                () const noexcept;
        const hostname&    get_responsible           () const noexcept;
        std::uint32_t      get_serial_number         () const noexcept;
        std::uint32_t      get_refresh_time          () const noexcept;
        std::uint32_t      get_retry_time            () const noexcept;
        std::uint32_t      get_expiry_time           () const noexcept;
        std::uint32_t      get_negative_time_to_live () const noexcept;
};


using soa_query  = start_of_authority_query;
using soa_record = start_of_authority_record;


const record_type& soa_type() noexcept;
```

--------------------

```c++
#include <iotask/dns/txt.hpp>


using namespace iotask::dns;


class text_query : public hostname_query
{
    public:
        using hostname_query::hostname_query;


        const record_type& get_type() const noexcept final override;
};


class text_record : public hostname_record
{
    public:
        text_record
        (
            hostname      name,
            std::uint32_t time_to_live,
            std::string   text
        ) noexcept;


        const record_type& get_type () const noexcept final override;
        string_view        get_text () const noexcept;
};


using txt_query  = text_query;
using txt_record = text_record;


const record_type& txt_type() noexcept;
```

--------------------

### Overview ###

The DNS subsystem provides support for the three record types involved in
hostname resolution (A, AAAA, and CNAME) and some of the other most common,
namely ANY, MX, NS, SOA, PTR, and TXT. Since DNS records are simple data
structures with no particular invariants, their usage should be obvious from
this page's synopsis.

IOtask's DNS subsystem is designed to be fully modular and extensible. The user
can [[define additional record types|Extending the DNS subsystem]] at will.
