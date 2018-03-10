This page provides a brief summary and documentation links for each public IOtask header:

- [`<iotask/adhoc.hpp>`](#header-iotaskadhochpp)

- [`<iotask/buffer.hpp>`](#header-iotaskbufferhpp)

- [`<iotask/channel.hpp>`](#header-iotaskchannelhpp)

- [`<iotask/dns.hpp>`](#header-iotaskdnshpp)

- [`<iotask/dns/aaaa.hpp>`](#header-iotaskdnsaaaahpp)

- [`<iotask/dns/a.hpp>`](#header-iotaskdnsahpp)

- [`<iotask/dns/any.hpp>`](#header-iotaskdnsanyhpp)

- [`<iotask/dns/cname.hpp>`](#header-iotaskdnscnamehpp)

- [`<iotask/dns/fetcher.hpp>`](#header-iotaskdnsfetcherhpp)

- [`<iotask/dns/hostname.hpp>`](#header-iotaskdnshostnamehpp)

- [`<iotask/dns/message.hpp>`](#header-iotaskdnsmessagehpp)

- [`<iotask/dns/mx.hpp>`](#header-iotaskdnsmxhpp)

- [`<iotask/dns/ns.hpp>`](#header-iotaskdnsnshpp)

- [`<iotask/dns/protocol.hpp>`](#header-iotaskdnsprotocolhpp)

- [`<iotask/dns/ptr.hpp>`](#header-iotaskdnsptrhpp)

- [`<iotask/dns/resolver.hpp>`](#header-iotaskdnsresolverhpp)

- [`<iotask/dns/soa.hpp>`](#header-iotaskdnssoahpp)

- [`<iotask/dns/txt.hpp>`](#header-iotaskdnstxthpp)

- [`<iotask/dns/validation.hpp>`](#header-iotaskdnsvalidationhpp)

- [`<iotask/event.hpp>`](#header-iotaskeventhpp)

- [`<iotask/everything.hpp>`](#header-iotaskeverythinghpp)

- [`<iotask/hostname.hpp>`](#header-iotaskhostnamehpp)

- [`<iotask/inspection.hpp>`](#header-iotaskinspectionhpp)

- [`<iotask/io.hpp>`](#header-iotaskiohpp)

- [`<iotask/iostream.hpp>`](#header-iotaskiostreamhpp)

- [`<iotask/ip.hpp>`](#header-iotaskiphpp)

- [`<iotask/latch.hpp>`](#header-iotasklatchhpp)

- [`<iotask/listener.hpp>`](#header-iotasklistenerhpp)

- [`<iotask/notifier.hpp>`](#header-iotasknotifierhpp)

- [`<iotask/pipe.hpp>`](#header-iotaskpipehpp)

- [`<iotask/reactor.hpp>`](#header-iotaskreactorhpp)

- [`<iotask/scheduler.hpp>`](#header-iotaskschedulerhpp)

- [`<iotask/task.hpp>`](#header-iotasktaskhpp)

- [`<iotask/tcp.hpp>`](#header-iotasktcphpp)

- [`<iotask/timer.hpp>`](#header-iotasktimerhpp)

- [`<iotask/udp.hpp>`](#header-iotaskudphpp)

- [`<iotask/version.hpp>`](#header-iotaskversionhpp)

- [`<iotask/watchdog.hpp>`](#header-iotaskwatchdoghpp)

--------------------

### Header `<iotask/adhoc.hpp>` ###

Definition of the ad-hoc task model.

- [[Ad-hoc model overview]]

- [[Ad-hoc prototypes]]

- [[Ad-hoc static callables]]

- [[Ad-hoc static promises]]

- [[Ad-hoc steps]]

- [[Ad-hoc tasks]]

- [[Ad-hoc task pools]]

- [[Ad-hoc singletons]]

--------------------

### Header `<iotask/buffer.hpp>` ###

Ring buffers.

- [[Buffers]]

--------------------

### Header `<iotask/channel.hpp>` ###

Bidirectional FIFO queues.

- [[Channels]]

--------------------

### Header `<iotask/dns.hpp>` ###

Includes all the DNS headers.

- [[DNS overview]]

--------------------

### Header `<iotask/dns/aaaa.hpp>` ###

IPv6 address DNS records.

- [[Supported DNS records]]

--------------------

### Header `<iotask/dns/a.hpp>` ###

IPv4 address DNS records.

- [[Supported DNS records]]

--------------------

### Header `<iotask/dns/any.hpp>` ###

ANY DNS pseudo-records.

- [[Supported DNS records]]

--------------------

### Header `<iotask/dns/cname.hpp>` ###

Canonical name DNS records.

- [[Supported DNS records]]

--------------------

### Header `<iotask/dns/fetcher.hpp>` ###

Hostname fetcher based on the DNS subsystem.

- [[Hostname resolution]]

--------------------

### Header `<iotask/dns/hostname.hpp>` ###

Common code for hostname-based DNS records.

- [[Extending the DNS subsystem]]

--------------------

### Header `<iotask/dns/message.hpp>` ###

DNS messages.

- [[DNS overview]]

--------------------

### Header `<iotask/dns/mx.hpp>` ###

Mail exchange DNS records.

- [[Supported DNS records]]

--------------------

### Header `<iotask/dns/ns.hpp>` ###

Nameserver DNS records.

- [[Supported DNS records]]

--------------------

### Header `<iotask/dns/protocol.hpp>` ###

Base classes for DNS records, queries, and record types.

- [[DNS overview]]

--------------------

### Header `<iotask/dns/ptr.hpp>` ###

Reverse lookup DNS records.

- [[Supported DNS records]]

--------------------

### Header `<iotask/dns/resolver.hpp>` ###

DNS query resolution.

- [[DNS overview]]

--------------------

### Header `<iotask/dns/soa.hpp>` ###

Start-of-authority DNS records.

- [[Supported DNS records]]

--------------------

### Header `<iotask/dns/txt.hpp>` ###

Text DNS records.

- [[Supported DNS records]]

--------------------

### Header `<iotask/dns/validation.hpp>` ###

DNS message validation and parsing.

- [[Extending the DNS subsystem]]

--------------------

### Header `<iotask/event.hpp>` ###

Event objects.

- [[Events]]

--------------------

### Header `<iotask/everything.hpp>` ###

Convenience header that includes every enabled IOtask component.

- [[Configuring IOtask]]

--------------------

### Header `<iotask/hostname.hpp>` ###

Internet hostname manipulation and resolution.

- [[Hostnames]]

- [[Hostname resolution]]

--------------------

### Header `<iotask/inspection.hpp>` ###

Event state inspection.

- [[Event inspection]]

--------------------

### Header `<iotask/io.hpp>` ###

Base classes for all IOs.

- [[IOs]]

--------------------

### Header `<iotask/iostream.hpp>` ###

Standard iostream adapters over IOtask's stream IOs.

- [[Iostream adapters]]

--------------------

### Header `<iotask/ip.hpp>` ###

Internet protocol declarations, as well as IP address formatting and parsing.

- [[IP]]

--------------------

### Header `<iotask/latch.hpp>` ###

Notifier dividers which are triggered once every N notifications.

- [[Latches]]

--------------------

### Header `<iotask/listener.hpp>` ###

Base classes for all listeners.

- [[Listeners]]

--------------------

### Header `<iotask/notifier.hpp>` ###

Event primitives that can be triggered on demand.

- [[Notifiers]]

--------------------

### Header `<iotask/pipe.hpp>` ###

Unidirectional FIFO queues.

- [[Pipes]]

--------------------

### Header `<iotask/reactor.hpp>` ###

Event polling.

- [[Reactors]]

--------------------

### Header `<iotask/scheduler.hpp>` ###

Task schedulers.

- [[Schedulers]]

--------------------

### Header `<iotask/task.hpp>` ###

Base classes for all tasks and task pools, implemented by task models.

- [[Task models]]

--------------------

### Header `<iotask/tcp.hpp>` ###

TCP support.

- [[TCP]]

--------------------

### Header `<iotask/timer.hpp>` ###

Time-based event triggering.

- [[Timers]]

--------------------

### Header `<iotask/udp.hpp>` ###

UDP support.

- [[UDP]]

- [[UDP sessions]]

--------------------

### Header `<iotask/version.hpp>` ###

IOtask version reporting.

- [[Version reporting]]

--------------------

### Header `<iotask/watchdog.hpp>` ###

Watchdog timers.

- [[Watchdogs]]
