## Release Head:
```
commit 8b02c2c48d875d98de0eb3a7fef5c632ef4976f3 (tag: edx-west/release-20141014, origin/release)
Merge: e1a4e0a 97c7a4d
Author: stv <stv@stanford.edu>
Date:   Thu Oct 16 10:54:56 2014 -0700

    Release to production

    from Stanford-Online:rc
    into Stanford-Online:release
```

We merged upstream from tag `hotfix-2014-10-14`.

Stanford-specific changes include updates to the Help Modal and CME
registration.

We also rebased our ORA2 fork off the most recent upstream release. Our
release HEAD is now
10c95f7de756415d62fa1b4f3299a070c5c45c9f (tag: stanford/release/2014-10-14).

## Configuration Cherry-picks:

```
commit eafcf85dafb6122a643b76c451cc55685056683b
Author: stv <stv@stanford.edu>
Date:   Tue Oct 14 18:18:53 2014 -0700

    Mark CME as 'production'

    This was needed to disable HTTP AUTH.

commit b45eb5026a69939368039c6065d84af9cfc71b82
Author: Fred Smith <fred.smith@fredsmith.org>
Date:   Tue Oct 14 14:18:07 2014 -0400

    replace geturl with a shell out to curl - to fix broken certificate management
```

## Migrations
- needed for LMS
