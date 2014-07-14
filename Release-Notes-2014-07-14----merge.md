# Release head
[b48eded](https://github.com/Stanford-Online/edx-platform/commit/b48eded0413666f5c296e5fd08a51b90d53d5bc4)

## Merge
[db74df7](https://github.com/Stanford-Online/edx-platform/commit/db74df72ba127014030a79139a833429746980bf)

## Cherry-picks
None; everything came through pull requested merges.

## Configuration

Run Django migrations for lms.

## Noteworthy features/items
* Merge from upstream
* Opaque Keys library refactorings caused much stürm und drang around merging and testing
* Much improved (but far from perfect) A/B testing framework
* Single-commit merge of Jason's timed exams hack (marked HACK)
* Registration page age ranges limited to a sliding window of 100 years
* Numerous improvements to external dependencies (e.g., Ora2 feature enhancements) picked up in this release
