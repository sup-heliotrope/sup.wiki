This page describes general install process of sup.

If your OS is not listed in [[Home#Platform-specific-instructions]],
this page might be helpful.

## C libraries

The following C libraries and their header files are required.
It's recommended to install them via your system's native package manager
like [rpm].

* ncursesw
* uuid
* zlib

Also, a C/C++ compiler like GCC or clang is needed.

## Ruby

Sup runs on [MRI Ruby](http://www.ruby-lang.org/).
Ruby versions from 2.0 onwards are supported, but only 2.4+ are regularly tested.

Also, ruby's header files are required since we need to build some
[extenions].

You can install Ruby via either your system's native package manager or
3rd-party tools like [rvm] or [rbenv].

## Xapian Ruby bindings

By default, Sup will try to install the
[xapian-ruby](https://rubygems.org/gems/xapian-ruby) gem,
which bundles a copy of the Xapian bindings for Ruby
and builds them from source.

You may prefer to install the Xapian bindings from
your system package manager instead, or build them
[from source](https://xapian.org/docs/bindings/ruby/),
if the xapian-ruby gem is not working.
In these cases, set `SUP_SKIP_XAPIAN_GEM_INSTALL`
in your environment when you install Sup.
This will skip the dependency on the xapian-ruby gem.
You will need to ensure the Xapian bindings are visible
in `RUBYLIB` when running Sup.

## Other dependencies in Ruby

Now you can just install sup via `gem i sup` and rubygems can install all
dependencies in Ruby automatically.

If you're running sup from source, see
[[Running from git#Install-dependencies-in-Ruby]] for how to
install dependencies via [bundler].

## Next step

See [[New User Guide]].

[rvm]: https://rvm.io/
[rbenv]: https://github.com/sstephenson/rbenv
[extenions]: http://www.ruby-doc.org/docs/ProgrammingRuby/html/ext_ruby.html
[Rubygems]: https://rubygems.org/
[bundler]: http://gembundler.com/
[rpm]: http://www.rpm.org/
