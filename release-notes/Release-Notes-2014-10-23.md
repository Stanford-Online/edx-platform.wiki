## Release Head:
```
commit bc9c5a356d02808a08c1f69bf327e973859ba959 (tag: edx-west/release-20141023, origin/release, release)
Merge: 8b02c2c 64373e4
Author: Jason Bau <jbau@stanford.edu>
Date:   Thu Oct 23 12:41:47 2014 -0700

    Merge branch 'rc' into release
```

No merges this release, but the release was dominated by firefighting an
ORA2 bug which led to peer assessments being saved against the wrong
submission.  

That was addressed in https://github.com/Stanford-Online/edx-ora2/pull/5

Release head in Stanford-Online/edx-ora2:
```
commit 844326f094407c4dca9a5f6c1e026732e721a9a5 (HEAD, tag: stanford/release/2014-10-23, origin/master, origin/HEAD)
Merge: 10c95f7 97e8673
Author: Jason Bau <jbau@stanford.edu>
Date:   Thu Oct 23 00:36:01 2014 -0700

    Merge pull request #5 from stvstnfrd/uuid/verify
    
    Verify submission_uuid when creating assessments
```

Stanford-specific changes include the student submissions report, course price
display feature, and our version of the Done XBlock

We did cherry-pick in one edx.org change in anticipation of releasing
the insights dashboard.

```
commit 98791159be5942309efefeb47293eda31250541c
Author: Carlos Andrés Rocha <rocha@edx.org>
Date:   Fri Oct 3 14:15:41 2014 -0400

    List all courses during OAut2/OpenID Connect
    
    Previously, only courses respective to the branded instance were returned.
    
    AN-3610
```

## Migrations
- None
