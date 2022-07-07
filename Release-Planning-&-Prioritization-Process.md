## Releases

Releases are comprised of issues which are organized into milestones, one milestone equals one release. In order to ensure that Kyverno evolves in a way which is addressing the most valuable or pressing concerns of its user base, there must be some system of organization to determine which of those issues will make the release and which won't. With hundreds of issues which exist and more being created all the time, some process must be established which sets a priority order to those issues.

## Process

1. Kanbans are used for initial organization of both features and fixes (issues) into a release milestone. The issues accepted into the bucket are labeled with a milestone.
1. A Contributor's meeting is set aside as a release planning meeting in which the following actions take place:
    * Issues are accepted into or rejected from the milestone.
    * A label indicating priority is assigned to each issue after weighing its impact and severity. Each issue may have only one label of either `release-critical`, `release-high`, `release-medium`, or `release-low`.
    * Critical issues are the highest priority and MUST NOT be bumped to another release milestone.
    * High issues are the second highest priority and SHOULD NOT be bumped to another release milestone.
    * Medium issues are the third highest priority and MAY be bumped to another release milestone.
    * Low issues are the fourth highest priority and MAY be bumped to another release milestone.
1. Development proceeds according to the release labels with Critical issues being the first to be worked on and completed.
1. When the freeze date for a release has been met, any remaining issues in that release milestone must be either bumped to the next release milestone or untagged for any release milestone thereby being removed from any/all milestones. If an issue is bumped, its priority must be increased unless it was low to begin with. For example, if an issue labeled `release-medium` is bumped to the next release milestone, it must be unlabled and relabled with `release-high`.