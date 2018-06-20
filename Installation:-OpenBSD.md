1. `$ sudo pkg_add xapian-core`
1. `$ cd /tmp`
1. `$ wget http://oligarchy.co.uk/xapian/1.2.15/xapian-bindings-1.4.5.tar.xz && tar xfz xapian-bindings-1.4.5.tar.xz && cd xapian-bindings-1.4.5 && ./configure CXX="clang++ -std=c++11 -stdlib=libc++" && make`
1. `$ sudo make install`
1. `$ gem install sup`
1. (optional) `$ sudo pkg_add gnupg-2.0.22p0 && gem install gpgme`
1. `$ sup-config`
1. `$ sup`

This is only tested on OpenBSD 5.5 and 5.6. Other versions will likely
need different versions of the xapian-ruby bindings.

Note that as OpenBSD's console defaults to exporting `TERM=vt220` (and
sup will crash if it thinks the terminal it's running in doesn't have
color support), you should set this variable to something else if you're
not running sup in X (`rxvt` should work).