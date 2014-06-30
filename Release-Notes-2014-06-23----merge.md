# Release head
[f0a1198](https://github.com/Stanford-Online/edx-platform/commit/f0a11988b4342e4de13f6bdb48c138e227a92162)

## Merge
[2e36fb2](https://github.com/Stanford-Online/edx-platform/commit/2e36fb293bf853d16c6ed9dab80d65cf05a9907a)

## Cherry-picks
| Commit  |    Date     | Subject |
|---------|-------------|---------|
| c2bce25 | 2014-06-23 | Add theming to dashboard, about, register pages |
| b121a15 | 2014-05-23 | fix metrics tab |

## Configuration

Run Django migrations for cms/lms.

Mongo index changes:

```
db.location_map.ensureIndex({'org': 1, 'offering': 1}, {'background':true});
db.location_map.ensureIndex({'schema': 1}, {'background':true});

db.modulestore.ensureIndex({'_id.category': 1}, {'background':true});
db.modulestore.ensureIndex({'_id.tag': 1, '_id.org': 1, '_id.course': 1, 'definition.children': 1}, {'background':true});

db.fs.files.ensureIndex({'_id.tag': 1, '_id.org': 1, '_id.course': 1, '_id.category': 1}, {'background':true});
db.modulestore.active_versions.ensureIndex({'org': 1, 'offering': 1}, {'background':true});
db.modulestore.structures.ensureIndex({'previous_version': 1}, {'background':true});
db.modulestore.definitions.ensureIndex({'category': 1}, {'background':true});
```


Hotfix 1 - Fix Shib login
================

## Release head
[9513df1](https://github.com/Stanford-Online/edx-platform/commit/9513df1edf9e388fc7ed0d6cccde06ee5e89c191)

## Cherry-picks
| Commit  |    Date     | Subject |
|---------|-------------|---------|
| b89fcec | 2014-06-27 |  Hotfix course_specific_reg/login for OpaqueKeys |




Hotfix 2 - Forum Upgrade and Search Reindex
================

30-June-2014, Sef

Problem, 500's on new users, couldn't access Forum.  Found to be new code that was causing an API incompatibility btw. current code and comment service.  

The fix was first, to push master of forum to stage and prod.  [c4f5a1f2b3][forumhash] 4-June.  Then we ran these two commands to recreate elasticsearch indexes

```
   heroku run rake search:create_index --app=stanford-edx-forums-stage
   heroku run rake search:rebuild --app=stanford-edx-forums-stage
```

Changes made to stage, prod, carnegie, and CME in that order.

  [forumhash]: https://github.com/Stanford-Online/cs_comments_service/commit/c4f5a1f2b3bf64d92f2896123c1017ac21082b11

