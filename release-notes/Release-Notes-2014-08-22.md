jrbl, 22 Aug 2014

## Info

SHA ```28a237723cd75c2f051963383fa60e6468c75b60```, Tag ```edx-west/release-20140822```

Migrations: 2, both related to ora2. One for their leaderboard, and one adding the trackchanges table. Migrations run across all our environments.

## Features

* Initial TrackChanges implementation installed
* Help Center button made big and pretty
* Ora2 version bump
* configuration updates for course tiles and convenience redirects


## Special Instructions

After trackchanges initial implementation lands upstream, we should revert our patch to ```requirements/edx/github.txt``` and return to tracking whatever version of ora2 is in our upstream merge.  In the meantime, we'll have to manually rebase the trackchanges work and update the ora2 SHA that file.
