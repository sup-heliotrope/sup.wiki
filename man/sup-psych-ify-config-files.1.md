% SUP-SYNC(1) Sup User Manual
% Sup was originally written by William Morgan <wmorgan-sup@masanjin.net> and is now developed and maintained by the Sup developers
% September 3, 2014

# NAME

sup-psych-ify-config-files - migrate Sup configuration

# SYNOPSIS

sup-psych-ify-config-files

# DESCRIPTION

**YAML migration is deprecated by Ruby 2.1 and newer.**

If sup-psych-ify-config-files is executed by Ruby <= 2.0 it migrates the
*$HOME/.sup/sources.yaml* configuration file by reading it with the SYCK YAML
parser and emitting the results with the Psych YAML emitter.

Read more on the Sup wiki

https://github.com/sup-heliotrope/sup/wiki/Migration-0.13-to-0.14

# FILES

$HOME/.sup/config.yaml
:   Sup configuration file

$HOME/.sup/sources.yaml
:   Configuration file for Sup mail sources

# SEE ALSO

sup(1), sup-add(1), sup-config(1), sup-dump(1)

# REPORTING BUGS

You are welcome to submit bug reports to the Sup issue tracker, located at

<https://github.com/sup-heliotrope/sup/issues>

# CONTACT INFORMATION

The Sup web page:
:   <https://sup-heliotrope.github.io/>

Code repository:
:   <https://github.com/sup-heliotrope/sup/>

Sup Wiki:
:   <https://github.com/sup-heliotrope/sup/wiki/>

Sup IRC channel:
:   \#sup @ freenode.net

Mailing list:
:   supmua@googlegroups.com

    supmua+subscribe@googlegroups.com

    Archives: <https://groups.google.com/d/forum/supmua/>

# COPYRIGHT

Copyright © 2006-2009 William Morgan <mworgan-sup@masanjin.net>

Copyright @ 2013-2014 Sup developers

Permission is granted to copy and distribute this manual under the terms of the
GNU General Public License; either version 2 or (at your option) any later
version.
