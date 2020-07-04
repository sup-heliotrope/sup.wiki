Checklist:

* Generate new CONTRIBUTORS: [git-rank-contributors](https://github.com/jwiegley/git-scripts/blob/master/git-rank-contributors)
* Update [ReleaseNotes](https://github.com/sup-heliotrope/sup/blob/develop/ReleaseNotes)
* Update [History.txt](https://github.com/sup-heliotrope/sup/blob/develop/History.txt)
* Create release branch (not necessarily to be published)
* Update version number in [lib/sup/version.rb](https://github.com/sup-heliotrope/sup/blob/develop/lib/sup/version.rb)
* Create release commit with these changes
* Tag (and sign!) with release-*.*.*
* Merge tag into master
* Merge tag _except_ version.rb into develop
* Push branches and tag
* Create gem (set environment variable REL to the new version number)
* Upload gem
* Announce the release to sup-talk and sup-devel
