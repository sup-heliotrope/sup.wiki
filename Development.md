# Development

* [[Development:-Administration-and-Team]]
* [[Development:-Maildir-SyncBack]]
* [[Development:-UTF-8]]
* [[Development:-Releasing-a-new-sup]]
* [[Development:-Crypto]]
* [[Development:-Maildir-Root]]

## Useful pages

* [[Running from git]]
* [[Running More Than One Sup At A Time]]
* [[Using RVM for different ruby environments]]
* [[Programmatically Accessing Sups Index]]
* [[Contributing]]

## Community
* [Mailinglist](https://github.com/sup-heliotrope/sup/wiki#elsewhere)

## Roadmap

## Sup-0.13 line ([milestone](https://github.com/sup-heliotrope/sup/issues?milestone=3&state=closed))
* Efforts to support Ruby 1.8 will continue on the 'line-0.13' branch. Development for Ruby 1.9 has already started to diverge.

## Sup-0.14 ([milestone](https://github.com/sup-heliotrope/sup/issues?milestone=2&state=open))
* Continued bug fixes and stepwise feature implementations which do not break existing setups, supporting Ruby 1.9.
* [X] Migrate to Psych (issue #17)
* [X] Get rid of Iconv (issue #23)
* [X] Update to version 2 of the gpgme gem
* [X] Include maildir-syncback (should be postponed to second release)
* Migration instructions for users going 0.13 to 0.14: [[Migration-0.13-to-0.14]]

## Sup-future
* [/] Support Ruby 2.0.0 (milestone 2) and 1.9 (fails on RMail).
* [ ] Remove all deprecated and abandoned dependencies and components:
      * Switch to Mail from RMail
* [X] Implement IMAP syncback support ([[Development:-Maildir-SyncBack]])
* [X] Get UTF-8 encoding right ([[Development:-UTF-8]]) (the struggle will continue..)

## Roles and tasks
This list shows who is the main person responsible for each task. The responsibility may be shared and we hope several people will contribute to each:

- Releasing sups!: maintainers
- Managing the 'maildir-sync' branch: @ericweikl + maintainers
- Home page: @jof + maintainers
- Setting up a consistent infrastructure: maintainers

