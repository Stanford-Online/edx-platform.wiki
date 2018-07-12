# Tag / Branch of release head
e89f7f0 (HEAD, tag: edx-west/release-20140528, origin/edx-west/release, origin/edx-west/rc, edx-west/rc) Revert "Revert e34870bf3, return to upstream ora2"



# Composition:

## Merge
No merge this week.

## Notable Cherry-picks

| Content | Commit Hash | Date |
|---------|-------------|------|
| **Repeated because it was missed last week**: Metrics tab click handler fix and course level download buttons | [9bc7a518](https://github.com/edx/edx-platform/commit/9bc7a518ee22b5bbf11ff239d771ac6739f245ec) | Tue Feb 18 16:57:50 2014 -0800 |
| Bump edx-ora2 version to "release-2014-05-19T11.46" | [e89f7f0](https://github.com/edx/edx-platform/commit/e89f7f0b495eaf6fdcf2a2451c3398c1c7b0eed2) |  Wed May 28 16:32:49 2014 -0700
## Notable Configuration changes
* Added course tiles for 
  * Engineering/Nano/Summer2014
  * Medicine/MedStats/Summer2014
  * HumanitiesSciences/Econ-1/Summer2014
* Removed old MedStats tile
* Edited convenience domain names for nano, mathlearning, medstats, econ1
* Logging convenience domain names in a separate log file to measure usage
* Added correct mongo replica pair configuration