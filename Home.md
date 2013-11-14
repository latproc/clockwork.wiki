Welcome to the latproc wiki!

I am currently attempting several improvements to latproc and to the clockwork language. In particular:

* bug fixes as I become aware of them
* support for analogue input/output and encoders using the Beckhoff EtherCAT™ system
* addition of lists to the clockwork language, this will provide for clauses like "off WHEN ALL outputs ARE off" and several other set and list operations.
* reworking of the modbus interface to make it all much simpler and more compliant to the standard.
* restructuring of the code to make some of the builtin types more modular and to make the main loop more flexible.
* a compiler is incoming but still has a long way to go. I'll put it up here as soon as it starts to show promise.

As a result of this, the system performance has dropped, in particular where predicates refer to timers on other machines.

There is some documentation for the clockwork language and a introductory tutorial to help you get started. At present, the build instructions still need significant work. In order to make this much more use friendly we are now working on an IDE for the major platforms and reworking the rudimentary web interface that we've been putting up with for the last year.

At this point, we have not migrated the issues database to github but intend to do so at some point.

regards, Martin c/o the latproc project