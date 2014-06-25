# Release head


## Merge
[2e36fb2](https://github.com/edx/edx-platform/commit/2e36fb293bf853d16c6ed9dab80d65cf05a9907a)

## Cherry-picks
TODO: Giulio

## Configuration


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

