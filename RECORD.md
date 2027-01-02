# The complete record

Every public issue and pull request authored by [@EazyHood](https://github.com/EazyHood), newest first within each project.

Generated automatically on 2027-01-02. Do not edit by hand: `scripts/update.mjs` overwrites this file.

## zerocracy/judges-action

| | Title | State |
| --- | --- | --- |
| [#3739](https://github.com/zerocracy/judges-action/pull/3739) | #3738: Check that review pagination advances separately for each pull | open |
| [#3738](https://github.com/zerocracy/judges-action/issues/3738) | The submitted review tests can lose a whole repository when two pulls return the same cursor | open |
| [#3737](https://github.com/zerocracy/judges-action/pull/3737) | #3736: Check a replacement assignment after three events in one second | open |
| [#3736](https://github.com/zerocracy/judges-action/issues/3736) | The same-second tests allow a quick reassignment to end at the first removal | open |
| [#3735](https://github.com/zerocracy/judges-action/pull/3735) | #3734: Retry a single deferred collector without rewriting its reporting window | open |
| [#3734](https://github.com/zerocracy/judges-action/issues/3734) | An unchanged retry cursor can force a new fact ID without failing the deferred metric tests | open |
| [#3733](https://github.com/zerocracy/judges-action/pull/3733) | #3732: Check for a missing branch when the issue scans discover a pull | open |
| [#3732](https://github.com/zerocracy/judges-action/issues/3732) | Issue discovery tests miss a pull recorded with the wrong stale reason when its branch is unavailable | open |
| [#3731](https://github.com/zerocracy/judges-action/pull/3731) | #3730: Check pull authors recovered from reward and branch penalty facts | open |
| [#3730](https://github.com/zerocracy/judges-action/issues/3730) | Opening a pull from a reward or a branch penalty lacks a positive author check | open |
| [#3729](https://github.com/zerocracy/judges-action/pull/3729) | #3728: Check the churn passed to push and the run summary using the private file | open |
| [#3728](https://github.com/zerocracy/judges-action/issues/3728) | Two entry tests pass with an empty churn value in every push | open |
| [#3727](https://github.com/zerocracy/judges-action/pull/3727) | #3726: Use the author check when recovering missing authorship | open |
| [#3726](https://github.com/zerocracy/judges-action/issues/3726) | fix-missing-who credits GitHub ghost when recovering a deleted account | open |
| [#3725](https://github.com/zerocracy/judges-action/pull/3725) | #3724: Check the start time boundary in the job duration fallback | open |
| [#3724](https://github.com/zerocracy/judges-action/issues/3724) | The Jp.duration tests let a negative job duration through and can lose a zero-length attempt | open |
| [#3723](https://github.com/zerocracy/judges-action/pull/3723) | #3722: Check recovery when GitHub denies or loses the last workflow page | open |
| [#3722](https://github.com/zerocracy/judges-action/issues/3722) | A failed last page in Jp.recovered has no regression test for 403, 404 or 410 | open |
| [#3721](https://github.com/zerocracy/judges-action/pull/3721) | #3720: Check repository recovery across services with overlapping IDs | open |
| [#3720](https://github.com/zerocracy/judges-action/issues/3720) | The revive-repository tests miss a GitHub lookup or update on a GitLab fact | open |
| [#3719](https://github.com/zerocracy/judges-action/pull/3719) | #3718: Skip facts with a tombstone when checking missing repositories | open |
| [#3718](https://github.com/zerocracy/judges-action/issues/3718) | erase-repository probes and marks facts that already carry a tombstone | open |
| [#3717](https://github.com/zerocracy/judges-action/pull/3717) | #3716: Check which users the classifier looks up on GitHub | open |
| [#3716](https://github.com/zerocracy/judges-action/issues/3716) | The is-human-or-robot tests miss lookups for completed and non-GitHub facts | open |
| [#3715](https://github.com/zerocracy/judges-action/pull/3715) | #3714: Check milestone numbers against both the repository and the service | open |
| [#3714](https://github.com/zerocracy/judges-action/issues/3714) | The milestone-was-set tests miss collisions between repositories and services | open |
| [#3713](https://github.com/zerocracy/judges-action/pull/3713) | #3712: Distinguish label events on different issues and services | open |
| [#3712](https://github.com/zerocracy/judges-action/issues/3712) | The Jp.twice? tests let one issue suppress the same label on a different issue | open |
| [#3711](https://github.com/zerocracy/judges-action/pull/3711) | #760: Exercise ghost author recovery through the fake GitHub server | open |
| [#3709](https://github.com/zerocracy/judges-action/pull/3709) | #3707: Run the forbidden predecessor retry against the local GitHub server | open |
| [#3707](https://github.com/zerocracy/judges-action/issues/3707) | The forbidden predecessor test still calls stub_event after the GitHub events tests switched fixtures | open |
| [#3706](https://github.com/zerocracy/judges-action/pull/3706) | #3705: Check that two reporting windows rotate their own pending metrics | open |
| [#3705](https://github.com/zerocracy/judges-action/issues/3705) | The retry tests let one reporting window advance another window's cursor | open |
| [#3704](https://github.com/zerocracy/judges-action/pull/3704) | #3703: Check the next build window when a full listing has no total | open |
| [#3703](https://github.com/zerocracy/judges-action/issues/3703) | A full workflow listing without total_count hides an older default branch failure | open |
| [#3702](https://github.com/zerocracy/judges-action/pull/3702) | #3701: Distinguish approvals by repository and pull number in event tests | open |
| [#3701](https://github.com/zerocracy/judges-action/issues/3701) | Tests let one approval hide a different pull by the same reviewer | open |
| [#3700](https://github.com/zerocracy/judges-action/pull/3700) | #3699: Cover inline code and tilde examples when counting review suggestions | open |
| [#3699](https://github.com/zerocracy/judges-action/issues/3699) | The suggestion tests miss inline code that looks like an opening fence | open |
| [#3698](https://github.com/zerocracy/judges-action/pull/3698) | #3697: Check the file total when a directory listing remains incomplete after retry | open |
| [#3697](https://github.com/zerocracy/judges-action/issues/3697) | The total_files tests allow an incomplete subtree to count as zero files | open |
| [#3696](https://github.com/zerocracy/judges-action/pull/3696) | #3695: Format both coverage gap endpoints in UTC without changing the facts | open |
| [#3695](https://github.com/zerocracy/judges-action/issues/3695) | Reporting a short coverage gap changes the offsets stored on adjacent facts | open |
| [#3694](https://github.com/zerocracy/judges-action/pull/3694) | #3693: Pair failures with recoveries only for identifiable workflows | open |
| [#3693](https://github.com/zerocracy/judges-action/issues/3693) | A build with no workflow ID can repair an unrelated failure | open |
| [#3692](https://github.com/zerocracy/judges-action/pull/3692) | #3691: Exercise two archive checks when the first repository lookup returns 403 | open |
| [#3691](https://github.com/zerocracy/judges-action/issues/3691) | The archive check tests miss a 403 that drops a repository from the mask | open |
| [#3690](https://github.com/zerocracy/judges-action/pull/3690) | #3689: Check login reporting with a dedicated logger and the default logger | open |
| [#3689](https://github.com/zerocracy/judges-action/issues/3689) | The nick_of tests pass when successful login lookups ignore the supplied logger | open |
| [#3688](https://github.com/zerocracy/judges-action/pull/3688) | #3687: Check approval selection across string close times and offsets | open |
| [#3687](https://github.com/zerocracy/judges-action/issues/3687) | The approval tests let a textual close time be ignored | open |
| [#3686](https://github.com/zerocracy/judges-action/pull/3686) | #3685: Exercise both pagination boundaries when counting review suggestions | open |
| [#3685](https://github.com/zerocracy/judges-action/issues/3685) | The suggestion tests can miss a second page of either reviews or comments | open |
| [#3684](https://github.com/zerocracy/judges-action/pull/3684) | #3683: Check all eight reaction types on issue and review comments | open |
| [#3683](https://github.com/zerocracy/judges-action/issues/3683) | The appreciation tests miss changes to which reactions count | open |
| [#3682](https://github.com/zerocracy/judges-action/pull/3682) | #3681: Keep linked suggestion comments when a per-review lookup is missing | open |
| [#3681](https://github.com/zerocracy/judges-action/issues/3681) | A comment without a review ID can erase a known suggestion on another review | open |
| [#3680](https://github.com/zerocracy/judges-action/pull/3680) | #3679: Exercise workflow counting across two GitHub check pages | open |
| [#3679](https://github.com/zerocracy/judges-action/issues/3679) | Workflow tests miss a failed run beyond the first page of check runs | open |
| [#3678](https://github.com/zerocracy/judges-action/pull/3678) | #3677: Count suggestions on distinct reviews that share the deleted account ID | open |
| [#3677](https://github.com/zerocracy/judges-action/issues/3677) | Five review suggestions disappear when two deleted accounts share GitHub ID 10137 | open |
| [#3676](https://github.com/zerocracy/judges-action/pull/3676) | #3675: Keep the generated closure description in sync with a corrected merge | open |
| [#3675](https://github.com/zerocracy/judges-action/issues/3675) | A corrected closure still describes the merged pull as closed without a merge | open |
| [#3674](https://github.com/zerocracy/judges-action/pull/3674) | #3673: Count a release pair once when both timestamps equal the window boundary | open |
| [#3673](https://github.com/zerocracy/judges-action/issues/3673) | Two adjacent windows count the same zero-length release interval | open |
| [#3671](https://github.com/zerocracy/judges-action/pull/3671) | #3670 Exercise the 60-run cutoff while filling the default branch sample | open |
| [#3670](https://github.com/zerocracy/judges-action/issues/3670) | The default branch tests miss an off-by-one in the supplementary run limit | open |
| [#3669](https://github.com/zerocracy/judges-action/pull/3669) | #3166 Run the remaining quality-of-service conversation test against FakeGithub | open |
| [#3668](https://github.com/zerocracy/judges-action/pull/3668) | #3667 Reject directories at either output path before pulling | open |
| [#3667](https://github.com/zerocracy/judges-action/issues/3667) | The action calls pull when the factbase or SQLite output is a directory | open |
| [#3666](https://github.com/zerocracy/judges-action/pull/3666) | #3665 Check mapped values before appending metrics to the destination fact | open |
| [#3665](https://github.com/zerocracy/judges-action/issues/3665) | A rejected metric can leave earlier values appended to the fact | open |
| [#3664](https://github.com/zerocracy/judges-action/pull/3664) | #3663 Retry issue discovery after an incomplete opening date | open |
| [#3663](https://github.com/zerocracy/judges-action/issues/3663) | An issue returned without created_at aborts discovery before the next valid opening | open |
| [#3662](https://github.com/zerocracy/judges-action/pull/3662) | #3661 Defer backlog and pull samples when a Search count is missing | open |
| [#3661](https://github.com/zerocracy/judges-action/issues/3661) | A Search result without total_count breaks the backlog and pairs a pull count with nil | open |
| [#3660](https://github.com/zerocracy/judges-action/pull/3660) | #3659 Preserve the observation time in both GitHub identity refresh queries | open |
| [#3659](https://github.com/zerocracy/judges-action/issues/3659) | An overdue GitHub name or liveness check can miss a cycle at the refresh boundary | open |
| [#3658](https://github.com/zerocracy/judges-action/pull/3658) | #3657 Count drafted review comments from the time their review was submitted | open |
| [#3657](https://github.com/zerocracy/judges-action/issues/3657) | Historical review size includes draft comments before their review was submitted | open |
| [#3656](https://github.com/zerocracy/judges-action/pull/3656) | #3655 Keep buried issues inactive after a user or repository recovers | open |
| [#3655](https://github.com/zerocracy/judges-action/issues/3655) | Recovering a user or repository makes a buried issue eligible for assignment checks again | open |
| [#3654](https://github.com/zerocracy/judges-action/pull/3654) | #3653 Find the earliest provable build recovery when later successes exceed the API limit | open |
| [#3653](https://github.com/zerocracy/judges-action/issues/3653) | A build repair disappears from a historical QoS window after 1,000 later workflow successes | open |
| [#3652](https://github.com/zerocracy/judges-action/pull/3652) | #3651 Count failed pull request workflows when GitHub has no check jobs to list | open |
| [#3651](https://github.com/zerocracy/judges-action/issues/3651) | Failed pull request workflows disappear from the build count when GitHub lists no jobs | open |
| [#3650](https://github.com/zerocracy/judges-action/pull/3650) | #3649 Retry missing pull branches and line counts after a five-day interval | open |
| [#3649](https://github.com/zerocracy/judges-action/issues/3649) | A pull marked stale for its missing branch or size stays incomplete after GitHub supplies the value | open |
| [#3648](https://github.com/zerocracy/judges-action/pull/3648) | #3647 Honor longer Retry-After delays when resuming GitHub Search | open |
| [#3647](https://github.com/zerocracy/judges-action/issues/3647) | GitHub Search resumes before an explicit Retry-After delay has elapsed | open |
| [#3646](https://github.com/zerocracy/judges-action/pull/3646) | #3645 Keep missing pull line counts eligible for repair after closure | open |
| [#3645](https://github.com/zerocracy/judges-action/issues/3645) | Recording zero lines on an incomplete pull closure keeps fix-missing-hoc from repairing the size | open |
| [#3644](https://github.com/zerocracy/judges-action/pull/3644) | #3643 Treat the ghost account as an unknown reviewer identity when selecting approvals | open |
| [#3643](https://github.com/zerocracy/judges-action/issues/3643) | The shared ghost account can make a real approval look like a self-review | open |
| [#3642](https://github.com/zerocracy/judges-action/pull/3642) | #3641 Exclude pre-opening submissions when recording reviewer facts | open |
| [#3641](https://github.com/zerocracy/judges-action/issues/3641) | A submission dated before a pull opened can claim the reviewer fact and record a negative delay | open |
| [#3640](https://github.com/zerocracy/judges-action/pull/3640) | #3639 Identify the two quality windows by their fixture IDs | **merged** |
| [#3639](https://github.com/zerocracy/judges-action/issues/3639) | The abandoned-window test can mistake the dated quality fact for the empty one | closed |
| [#3638](https://github.com/zerocracy/judges-action/pull/3638) | #3637 Keep build samples pending when GitHub omits the workflow run list | open |
| [#3637](https://github.com/zerocracy/judges-action/issues/3637) | A moved workflow listing aborts the build success sample after repository lookup succeeds | open |
| [#3636](https://github.com/zerocracy/judges-action/pull/3636) | #3635 Use the pull timestamp when recording a closed GitHub event | open |
| [#3635](https://github.com/zerocracy/judges-action/issues/3635) | A closed pull event can give a pull request a lifetime of zero | open |
| [#3634](https://github.com/zerocracy/judges-action/pull/3634) | #3633 Check the identity of an issue before backfilling its opening or closure | open |
| [#3633](https://github.com/zerocracy/judges-action/issues/3633) | Issue backfill can record the opening or closure of a transferred ticket under its old coordinates | open |
| [#3632](https://github.com/zerocracy/judges-action/pull/3632) | #3631 Select the first dated removal after an issue assignment | open |
| [#3631](https://github.com/zerocracy/judges-action/issues/3631) | One undated history entry prevents an existing assignment from being marked unassigned | open |
| [#3630](https://github.com/zerocracy/judges-action/pull/3630) | #3629 Exercise a zero discovery marker with an explicit repository and search page | **merged** |
| [#3629](https://github.com/zerocracy/judges-action/issues/3629) | The zero-marker regression stops exercising discovery when fbe changes its fake repository ID | closed |
| [#3628](https://github.com/zerocracy/judges-action/pull/3628) | #760 Run the last three push lookup failures against the local GitHub server | **merged** |
| [#3623](https://github.com/zerocracy/judges-action/pull/3623) | #3622 Run dry updates on a temporary copy of the existing factbase | open |
| [#3622](https://github.com/zerocracy/judges-action/issues/3622) | Dry runs fail on an existing read-only factbase | open |
| [#3621](https://github.com/zerocracy/judges-action/pull/3621) | #3620 Preserve Git reference names in release comparisons and tree lookups | **merged** |
| [#3620](https://github.com/zerocracy/judges-action/issues/3620) | A hash or literal percent escape in a Git ref can select the wrong tree or drop a release comparison | closed |
| [#3619](https://github.com/zerocracy/judges-action/pull/3619) | #3618 Bound the contributor search before GitHub selects the first page | **merged** |
| [#3618](https://github.com/zerocracy/judges-action/issues/3618) | Later commits can fill the entire search page for an earlier contributor report | closed |
| [#3617](https://github.com/zerocracy/judges-action/pull/3617) | #3616 Select merged pulls by merge time in all three quality metrics | **merged** |
| [#3616](https://github.com/zerocracy/judges-action/issues/3616) | A pull merged just before its closure moves three quality metrics into the wrong period | closed |
| [#3615](https://github.com/zerocracy/judges-action/pull/3615) | #3614 Measure the workflow attempt available at the QoS cutoff | open |
| [#3614](https://github.com/zerocracy/judges-action/issues/3614) | A successful rerun can replace a failed build in a historical QoS window | open |
| [#3613](https://github.com/zerocracy/judges-action/pull/3613) | #3612 Refresh the diff totals supplied by GitHub during closure conversion | **merged** |
| [#3612](https://github.com/zerocracy/judges-action/issues/3612) | A converted pull closure can retain the size of an earlier diff | closed |
| [#3611](https://github.com/zerocracy/judges-action/pull/3611) | #3610 Preserve repository staleness when a GitHub user returns | **merged** |
| [#3610](https://github.com/zerocracy/judges-action/issues/3610) | A returning user can reactivate facts in a repository that is still missing | closed |
| [#3609](https://github.com/zerocracy/judges-action/pull/3609) | #3608 Use the first review at or after opening for both QoS delays | **merged** |
| [#3608](https://github.com/zerocracy/judges-action/issues/3608) | An inconsistent early review hides the first usable submission from both QoS delays | closed |
| [#3607](https://github.com/zerocracy/judges-action/pull/3607) | #3606 Check the source fork before counting unlinked pull workflows | **merged** |
| [#3606](https://github.com/zerocracy/judges-action/issues/3606) | An unlinked workflow on another fork can add a failed build to the wrong pull | closed |
| [#3605](https://github.com/zerocracy/judges-action/pull/3605) | #3604 Run all five scans in the multi-repository event pack | **merged** |
| [#3604](https://github.com/zerocracy/judges-action/issues/3604) | The multi-repository event test runs once despite requesting five scans | closed |
| [#3603](https://github.com/zerocracy/judges-action/pull/3603) | #3602 Verify both live revision IDs before copying pull totals into a review | **merged** |
| [#3602](https://github.com/zerocracy/judges-action/issues/3602) | An incomplete live revision pair can put unrelated change totals on a review | closed |
| [#3601](https://github.com/zerocracy/judges-action/pull/3601) | #3600 Count each resolved thread ID once across GraphQL pages | open |
| [#3600](https://github.com/zerocracy/judges-action/issues/3600) | Overlapping GraphQL pages inflate the number of resolved review threads | open |
| [#3599](https://github.com/zerocracy/judges-action/pull/3599) | #3598 Check the judge budget between missing-issue lookups | open |
| [#3598](https://github.com/zerocracy/judges-action/issues/3598) | A missing-issue scan keeps requesting GitHub data past the judge’s stopping threshold | open |
| [#3597](https://github.com/zerocracy/judges-action/pull/3597) | #3596 Check completion and tombstones before deleting a reopened pull’s closure | open |
| [#3596](https://github.com/zerocracy/judges-action/issues/3596) | Reopening a finished pull deletes its recorded closure before the event guard runs | open |
| [#3595](https://github.com/zerocracy/judges-action/pull/3595) | #3594 Skip undated label entries before creating an attachment fact | open |
| [#3594](https://github.com/zerocracy/judges-action/issues/3594) | An undated label event stops the timeline scan before a valid attachment | open |
| [#3593](https://github.com/zerocracy/judges-action/pull/3593) | #3592 Check the returned ticket identity before restoring a missing actor | open |
| [#3592](https://github.com/zerocracy/judges-action/issues/3592) | A transferred issue can supply the wrong closer to fix-missing-who | open |
| [#3591](https://github.com/zerocracy/judges-action/pull/3591) | #3590 Validate each multi-value metric before appending its first element | **merged** |
| [#3590](https://github.com/zerocracy/judges-action/issues/3590) | A rejected array can leave a metric marked as collected | closed |
| [#3587](https://github.com/zerocracy/judges-action/pull/3587) | #3586 Exercise the configured triage cutoff on both sides of the boundary | **merged** |
| [#3586](https://github.com/zerocracy/judges-action/issues/3586) | The configurable triage threshold test passes without searching for issues | closed |
| [#3584](https://github.com/zerocracy/judges-action/pull/3584) | #3583 Keep build measurements when a recovery page lacks a completion time | open |
| [#3583](https://github.com/zerocracy/judges-action/issues/3583) | An undated success on a later page aborts the build quality sample | open |
| [#3582](https://github.com/zerocracy/judges-action/pull/3582) | #3581 Use the configured scan time for an undated issue closure | **merged** |
| [#3581](https://github.com/zerocracy/judges-action/issues/3581) | Replaying a closed issue with no closure date writes the wall clock into history | closed |
| [#3580](https://github.com/zerocracy/judges-action/pull/3580) | #3579 Preserve existing counters when repairing partial pull comment data | **merged** |
| [#3579](https://github.com/zerocracy/judges-action/issues/3579) | Repairing a missing comment total appends extra values to existing counters | closed |
| [#3578](https://github.com/zerocracy/judges-action/pull/3578) | #3577 Keep release commit data when a file lacks its change count | open |
| [#3577](https://github.com/zerocracy/judges-action/issues/3577) | A file without a change count interrupts both release collectors | open |
| [#3576](https://github.com/zerocracy/judges-action/pull/3576) | #3575 Skip undated assignment events before inserting facts | open |
| [#3575](https://github.com/zerocracy/judges-action/issues/3575) | An undated assignment aborts collection before the next assignee is recorded | open |
| [#3574](https://github.com/zerocracy/judges-action/pull/3574) | #3573 Exclude inverted timestamp pairs from QoS lifetimes | **merged** |
| [#3573](https://github.com/zerocracy/judges-action/issues/3573) | QoS accepts negative issue and pull request lifetimes | closed |
| [#3572](https://github.com/zerocracy/judges-action/pull/3572) | #3571 Reuse repository names within a GitHub event scan | **merged** |
| [#3571](https://github.com/zerocracy/judges-action/issues/3571) | Formatting three issue events performs ten repository name lookups for two IDs | closed |
| [#3570](https://github.com/zerocracy/judges-action/pull/3570) | #3569 Retry transient pull lookups without committing incomplete opening facts | **merged** |
| [#3569](https://github.com/zerocracy/judges-action/issues/3569) | A forbidden pull lookup leaves an incomplete opening that discovery cannot retry | closed |
| [#3568](https://github.com/zerocracy/judges-action/pull/3568) | #3567 Verify the target fact before refreshing names or clearing stale flags | **merged** |
| [#3567](https://github.com/zerocracy/judges-action/issues/3567) | Refreshing a GitHub login can erase an unrelated issue from the factbase | closed |
| [#3566](https://github.com/zerocracy/judges-action/pull/3566) | #3565 Deduplicate completed workflow runs before selecting build samples | open |
| [#3565](https://github.com/zerocracy/judges-action/issues/3565) | A run repeated across pages changes both build duration and success samples | closed |
| [#3564](https://github.com/zerocracy/judges-action/pull/3564) | #3563 Exclude pending reviews from pull suggestion totals | **merged** |
| [#3563](https://github.com/zerocracy/judges-action/issues/3563) | The suggestion total includes drafted changes from pending reviews | closed |
| [#3562](https://github.com/zerocracy/judges-action/pull/3562) | #3561 Use downloaded line comments to count suggestions on closed pull events | open |
| [#3561](https://github.com/zerocracy/judges-action/issues/3561) | A closed pull event loses a suggestion already present in the downloaded comment list | open |
| [#3560](https://github.com/zerocracy/judges-action/pull/3560) | #3559 Preserve the supervised failure when writing its diagnostic log fails | **merged** |
| [#3559](https://github.com/zerocracy/judges-action/issues/3559) | A closed log stream changes the exception propagated from a supervised judge | closed |
| [#3558](https://github.com/zerocracy/judges-action/pull/3558) | #3557 Count each identified comment once per listing in code review facts | **merged** |
| [#3557](https://github.com/zerocracy/judges-action/issues/3557) | Repeated page boundaries inflate both comment totals on code review facts | closed |
| [#3556](https://github.com/zerocracy/judges-action/pull/3556) | #3555 Keep available build counts when a workflow listing omits the total | **merged** |
| [#3555](https://github.com/zerocracy/judges-action/issues/3555) | A workflow listing without a total aborts build counting for the remaining repositories | closed |
| [#3554](https://github.com/zerocracy/judges-action/pull/3554) | #3553 Date lost issue markers with the configured scan time | **merged** |
| [#3553](https://github.com/zerocracy/judges-action/issues/3553) | A newly discovered missing issue gets a future date during historical replays | closed |
| [#3552](https://github.com/zerocracy/judges-action/pull/3552) | #3551 Follow next links for issue and review comment reactions | open |
| [#3551](https://github.com/zerocracy/judges-action/issues/3551) | Positive reactions beyond the first page disappear from the appreciation count | open |
| [#3550](https://github.com/zerocracy/judges-action/pull/3550) | #3549 Recognize repeated copies of the same closure in paginated issue history | **merged** |
| [#3549](https://github.com/zerocracy/judges-action/issues/3549) | A repeated event on the next history page prevents the original closer from being restored | closed |
| [#3548](https://github.com/zerocracy/judges-action/pull/3548) | #3547 Check the assignment identity before looking up removal events | **merged** |
| [#3547](https://github.com/zerocracy/judges-action/issues/3547) | An assignment without a repository or issue stops checks for other assignees | closed |
| [#3546](https://github.com/zerocracy/judges-action/pull/3546) | #3545 Serve bodyless responses correctly in the local GitHub fixture | **merged** |
| [#3545](https://github.com/zerocracy/judges-action/issues/3545) | FakeGithub sends a JSON body and Content-Length on HTTP 204 responses | closed |
| [#3544](https://github.com/zerocracy/judges-action/pull/3544) | #3543 Read the issue event history once per scan for multiple assignees | open |
| [#3543](https://github.com/zerocracy/judges-action/issues/3543) | Each assignee downloads and sorts the same issue history again during unassignment checks | open |
| [#3542](https://github.com/zerocracy/judges-action/pull/3542) | #3541 Validate the shape of the entire repository list before expanding masks | **merged** |
| [#3541](https://github.com/zerocracy/judges-action/issues/3541) | An extra path component can turn a repository mask into an organization-wide scan | closed |
| [#3540](https://github.com/zerocracy/judges-action/pull/3540) | #3539 Preserve unrelated facts when rotating a metric retry cursor | **merged** |
| [#3539](https://github.com/zerocracy/judges-action/issues/3539) | Rotating the metric retry cursor removes an unrelated fact with the same ID | closed |
| [#3537](https://github.com/zerocracy/judges-action/pull/3537) | #3536 Count distinct suggestion comments across overlapping reviews | open |
| [#3536](https://github.com/zerocracy/judges-action/issues/3536) | Overlapping reviews and comments multiply the number of suggested changes | open |
| [#3535](https://github.com/zerocracy/judges-action/pull/3535) | #3534 Count each REST release once per repository in terrain and quality metrics | open |
| [#3534](https://github.com/zerocracy/judges-action/issues/3534) | A repeated release inflates the terrain count and adds a comparison against its own tag | open |
| [#3533](https://github.com/zerocracy/judges-action/pull/3533) | #3532 Track assignments made after a previous closure | open |
| [#3532](https://github.com/zerocracy/judges-action/issues/3532) | A closure from before a new assignment stops its unassignment scan | open |
| [#3531](https://github.com/zerocracy/judges-action/pull/3531) | #3530 Queue each pull once before paging its reviews | **merged** |
| [#3530](https://github.com/zerocracy/judges-action/issues/3530) | An overlapping pull listing can discard a repository's entire review count | closed |
| [#3529](https://github.com/zerocracy/judges-action/pull/3529) | #3528 Skip issue facts missing their repository during user classification | **merged** |
| [#3528](https://github.com/zerocracy/judges-action/issues/3528) | An issue number without a repository stops classification for other users | closed |
| [#3527](https://github.com/zerocracy/judges-action/pull/3527) | #3526 Count a simultaneous build recovery in either listing order | open |
| [#3526](https://github.com/zerocracy/judges-action/issues/3526) | The same two build results can produce different repair times when they finish together | open |
| [#3525](https://github.com/zerocracy/judges-action/pull/3525) | #3524 Retry the QoS sample when GitHub supplies neither pull change count | **merged** |
| [#3524](https://github.com/zerocracy/judges-action/issues/3524) | A merged pull with no diff statistics contributes a false zero to the QoS sample | closed |
| [#3523](https://github.com/zerocracy/judges-action/pull/3523) | #3522 Check fact identity before updating user and repository revival status | **merged** |
| [#3522](https://github.com/zerocracy/judges-action/issues/3522) | Reviving a user or repository can remove another fact with the same ID | closed |
| [#3521](https://github.com/zerocracy/judges-action/pull/3521) | #3520 Keep the full Vitals URL in the Actions summary | **merged** |
| [#3520](https://github.com/zerocracy/judges-action/issues/3520) | A closing parenthesis cuts off the Vitals link in the step summary | closed |
| [#3519](https://github.com/zerocracy/judges-action/pull/3519) | #3518 Select live metric facts for coverage and collection | open |
| [#3518](https://github.com/zerocracy/judges-action/issues/3518) | Stale and tombstoned metric facts can block today's measurements | open |
| [#3517](https://github.com/zerocracy/judges-action/pull/3517) | #3516 Skip work outside the configured QoS collection limits | **merged** |
| [#3516](https://github.com/zerocracy/judges-action/issues/3516) | Negative QoS limits can start a collector or abort the backlog scan | closed |
| [#3515](https://github.com/zerocracy/judges-action/pull/3515) | #3514 Leave the file count pending when no repository returns a listing | **merged** |
| [#3514](https://github.com/zerocracy/judges-action/issues/3514) | A missing Git tree can turn an unmeasured repository into a zero-file project | closed |
| [#3513](https://github.com/zerocracy/judges-action/pull/3513) | #3512 Attribute a first release to commit authors reachable at its tag | **merged** |
| [#3512](https://github.com/zerocracy/judges-action/issues/3512) | A first release can credit contributors who joined after its tag | closed |
| [#3511](https://github.com/zerocracy/judges-action/pull/3511) | #3510 Preserve regular issues when recovering pull openings | **merged** |
| [#3510](https://github.com/zerocracy/judges-action/issues/3510) | A pull opening lookup can retire an existing ordinary issue | closed |
| [#3509](https://github.com/zerocracy/judges-action/pull/3509) | #3508 Load FBE overwrite before stubbing closure conversion | **merged** |
| [#3508](https://github.com/zerocracy/judges-action/issues/3508) | The closure rollback test fails in isolation with seed 34531 | closed |
| [#3507](https://github.com/zerocracy/judges-action/pull/3507) | #3506 Discard incomplete workflow snapshots when measuring recovery time | **merged** |
| [#3506](https://github.com/zerocracy/judges-action/issues/3506) | A changing workflow count can hide the earliest build recovery | closed |
| [#3505](https://github.com/zerocracy/judges-action/pull/3505) | #3504 Honor GitHub boolean spellings when selecting dry runs and flags | **merged** |
| [#3504](https://github.com/zerocracy/judges-action/issues/3504) | A quoted dry-run value of True or TRUE selects a live update | closed |
| [#3503](https://github.com/zerocracy/judges-action/pull/3503) | #3502 Stop a delayed GitHub search at the judge deadline | open |
| [#3502](https://github.com/zerocracy/judges-action/issues/3502) | A delayed GitHub search can start after the judge has run out of time | open |
| [#3501](https://github.com/zerocracy/judges-action/pull/3501) | #3500 Retry both release metrics after a comparison conflict | **merged** |
| [#3500](https://github.com/zerocracy/judges-action/issues/3500) | A 409 while comparing releases interrupts the quality-of-service judge | closed |
| [#3499](https://github.com/zerocracy/judges-action/pull/3499) | #3498 Verify request counts for shared subtrees in the file metric | **merged** |
| [#3498](https://github.com/zerocracy/judges-action/issues/3498) | The large-tree tests miss repeated requests for the same subtree SHA | closed |
| [#3497](https://github.com/zerocracy/judges-action/pull/3497) | #3496 Check distinct attempt jobs before measuring build duration | open |
| [#3496](https://github.com/zerocracy/judges-action/issues/3496) | Repeated job IDs can hide a missing job in the build duration fallback | open |
| [#3495](https://github.com/zerocracy/judges-action/pull/3495) | #3494 Preserve window endpoints when building search and workflow queries | open |
| [#3494](https://github.com/zerocracy/judges-action/issues/3494) | Metric queries modify the supplied window and fail on frozen offset timestamps | open |
| [#3493](https://github.com/zerocracy/judges-action/pull/3493) | #3492 Count available review threads around null GraphQL nodes | open |
| [#3492](https://github.com/zerocracy/judges-action/issues/3492) | A null review thread interrupts comment collection for the whole pull | open |
| [#3491](https://github.com/zerocracy/judges-action/pull/3491) | #3490 Skip pauses that would put the next metric past the collection deadline | **merged** |
| [#3490](https://github.com/zerocracy/judges-action/issues/3490) | The pause between metrics can outlast the judge's collection window | closed |
| [#3489](https://github.com/zerocracy/judges-action/pull/3489) | #3488 Count each review and code comment once per pull in service metrics | open |
| [#3488](https://github.com/zerocracy/judges-action/issues/3488) | Overlapping REST pages inflate review and code comment samples in quality of service | open |
| [#3487](https://github.com/zerocracy/judges-action/pull/3487) | #3486 Use the issue closure timestamp for closed GitHub events | **merged** |
| [#3486](https://github.com/zerocracy/judges-action/issues/3486) | Closed issue events record the delivery timestamp instead of the issue closure time | closed |
| [#3484](https://github.com/zerocracy/judges-action/pull/3484) | #3483 Use the review submission time for approval events | open |
| [#3483](https://github.com/zerocracy/judges-action/issues/3483) | Pull approval facts use the event creation time even when the submission time is present | open |
| [#3482](https://github.com/zerocracy/judges-action/pull/3482) | #3481 Propagate stale GitHub identities with two transaction queries | **merged** |
| [#3481](https://github.com/zerocracy/judges-action/issues/3481) | Propagating a stale user marker runs a separate factbase query per user | closed |
| [#3480](https://github.com/zerocracy/judges-action/pull/3480) | #3479 Reuse each pull's review-comment total during a backfill | **merged** |
| [#3479](https://github.com/zerocracy/judges-action/issues/3479) | Backfilling review comments refetches the same pull for each historical fact | closed |
| [#3478](https://github.com/zerocracy/judges-action/pull/3478) | #3477 Defer release collection when the predecessor tag lookup is forbidden | **merged** |
| [#3477](https://github.com/zerocracy/judges-action/issues/3477) | An unavailable predecessor tag makes an existing release look like the first one | closed |
| [#3476](https://github.com/zerocracy/judges-action/pull/3476) | #3475 Walk the gaps between known issues and reuse one tombstone lookup | **merged** |
| [#3475](https://github.com/zerocracy/judges-action/issues/3475) | `find-missing-issues` looks up the same tombstone for every number in a gap | closed |
| [#3474](https://github.com/zerocracy/judges-action/pull/3474) | #3473 Deduplicate pull comments before deriving metrics and fetching reactions | **merged** |
| [#3473](https://github.com/zerocracy/judges-action/issues/3473) | Repeating an inline or conversation comment inflates several pull metrics | closed |
| [#3472](https://github.com/zerocracy/judges-action/pull/3472) | #3471 Use the merge time when a pull lacks a closure timestamp | **merged** |
| [#3471](https://github.com/zerocracy/judges-action/issues/3471) | Missing closed_at dates a confirmed merge at scan time and admits a later approval | closed |
| [#3470](https://github.com/zerocracy/judges-action/pull/3470) | #3469 Ignore suggestion fences inside HTML comment blocks | **merged** |
| [#3469](https://github.com/zerocracy/judges-action/issues/3469) | Review suggestions hidden inside HTML comment blocks count as visible changes | closed |
| [#3468](https://github.com/zerocracy/judges-action/pull/3468) | #3467 Skip pull requests when recovering issue closures | **merged** |
| [#3467](https://github.com/zerocracy/judges-action/issues/3467) | The issue closure judge records a closed pull request as an ordinary issue | closed |
| [#3466](https://github.com/zerocracy/judges-action/pull/3466) | #3465 Defer Search when the rate-limit response cannot be parsed | **merged** |
| [#3465](https://github.com/zerocracy/judges-action/issues/3465) | Unreadable rate-limit JSON aborts Search instead of deferring the query | closed |
| [#3464](https://github.com/zerocracy/judges-action/pull/3464) | #3463 Fall back to attempt jobs for unusable workflow timings | **merged** |
| [#3463](https://github.com/zerocracy/judges-action/issues/3463) | An invalid timing value can produce a negative build duration or stop the QoS judge | closed |
| [#3462](https://github.com/zerocracy/judges-action/pull/3462) | #3461 Count each submitted review ID once across GraphQL pages | open |
| [#3461](https://github.com/zerocracy/judges-action/issues/3461) | Overlapping review pages inflate the submitted review count | open |
| [#3460](https://github.com/zerocracy/judges-action/pull/3460) | #3459 Explain how to check the Judges step without a Zerocracy account | **merged** |
| [#3459](https://github.com/zerocracy/judges-action/issues/3459) | The configuration guide still requires a Zerocracy token for the dry run | closed |
| [#3458](https://github.com/zerocracy/judges-action/pull/3458) | #3457 Keep the last known release when the final version check fails | **merged** |
| [#3457](https://github.com/zerocracy/judges-action/issues/3457) | A failed release refresh makes the summary contradict the upgrade warning | closed |
| [#3456](https://github.com/zerocracy/judges-action/pull/3456) | #3455 Complete the default-branch sample when GitHub truncates workflow runs | **merged** |
| [#3455](https://github.com/zerocracy/judges-action/issues/3455) | A busy repository can hide default-branch builds from the success rate | closed |
| [#3454](https://github.com/zerocracy/judges-action/pull/3454) | #3453 Stop counting review threads when a page repeats | **merged** |
| [#3453](https://github.com/zerocracy/judges-action/issues/3453) | Alternating review thread cursors keep comments_info requesting the same two pages | closed |
| [#3452](https://github.com/zerocracy/judges-action/pull/3452) | #3451 Keep builds with missing start times out of recovery pairs | **merged** |
| [#3451](https://github.com/zerocracy/judges-action/issues/3451) | An omitted workflow start time aborts the entire build sample even when usage is available | closed |
| [#3449](https://github.com/zerocracy/judges-action/pull/3449) | #3448 Record same-second removals of issue assignees | **merged** |
| [#3448](https://github.com/zerocracy/judges-action/issues/3448) | A same-second removal leaves an issue assignment active | closed |
| [#3447](https://github.com/zerocracy/judges-action/issues/3447) | Overlapping workflow runs across a quality window can yield a negative repair time | closed |
| [#3446](https://github.com/zerocracy/judges-action/pull/3446) | #2929 Keep pull measurements pending when repository lookup times out | **merged** |
| [#3445](https://github.com/zerocracy/judges-action/pull/3445) | #3443 Reconcile repeated active pull closures into one merge | **merged** |
| [#3444](https://github.com/zerocracy/judges-action/pull/3444) | #3442 Give deferred quality collectors a turn within the per-fact budget | **merged** |
| [#3443](https://github.com/zerocracy/judges-action/issues/3443) | Two active closures of the same pull request become two merge facts during repair | closed |
| [#3442](https://github.com/zerocracy/judges-action/issues/3442) | An unavailable quality metric consumes every cycle when the per-fact budget is one | closed |
| [#3441](https://github.com/zerocracy/judges-action/pull/3441) | #3440 Separate the run heading from earlier step summary text | **merged** |
| [#3440](https://github.com/zerocracy/judges-action/issues/3440) | A run heading joins the previous text in a step summary without a trailing newline | closed |
| [#3439](https://github.com/zerocracy/judges-action/pull/3439) | #3437 Defer historical service and deliverable metrics until each coverage window closes | **merged** |
| [#3438](https://github.com/zerocracy/judges-action/pull/3438) | #3436 Preserve caller time offsets when recording coverage windows | **merged** |
| [#3437](https://github.com/zerocracy/judges-action/issues/3437) | Historical quality and quantity runs measure future coverage windows before they end | closed |
| [#3436](https://github.com/zerocracy/judges-action/issues/3436) | Coverage scheduling leaves an incomplete window when the observation time has a frozen offset | closed |
| [#3435](https://github.com/zerocracy/judges-action/pull/3435) | #3432 Count release changes once across consecutive windows | **merged** |
| [#3434](https://github.com/zerocracy/judges-action/pull/3434) | #2924 Count workflow runs once across adjacent sampling windows | open |
| [#3433](https://github.com/zerocracy/judges-action/pull/3433) | #3430 Exclude workflow successes completed before the failure | **merged** |
| [#3432](https://github.com/zerocracy/judges-action/issues/3432) | A release published at a shared QoS window boundary contributes its size twice | closed |
| [#3431](https://github.com/zerocracy/judges-action/pull/3431) | #3429 Measure the first qualifying issue triage label | **merged** |
| [#3430](https://github.com/zerocracy/judges-action/issues/3430) | Concurrent runs can give a failed workflow a negative time to repair | closed |
| [#3429](https://github.com/zerocracy/judges-action/issues/3429) | An early label hides a later qualifying issue triage in the QoS sample | closed |
| [#3428](https://github.com/zerocracy/judges-action/pull/3428) | #2435 Compute the build success rate on each repository default branch | **merged** |
| [#3427](https://github.com/zerocracy/judges-action/pull/3427) | #2437 Count pushed commits when GitHub reports zero repository size | **merged** |
| [#3426](https://github.com/zerocracy/judges-action/pull/3426) | Verify single-page GitHub searches against real pagination links | **merged** |
| [#3425](https://github.com/zerocracy/judges-action/pull/3425) | Exercise metric timestamp collection at the GitHub quota boundary | **merged** |
| [#3424](https://github.com/zerocracy/judges-action/pull/3424) | Exercise quality-of-service metrics and rate decisions over GitHub HTTP | **merged** |
| [#3423](https://github.com/zerocracy/judges-action/pull/3423) | Exercise GitHub event collection over HTTP and respect the configured release endpoint | **merged** |
| [#3422](https://github.com/zerocracy/judges-action/pull/3422) | Exercise terrain metrics and GitHub quota handling over HTTP | open |
| [#3421](https://github.com/zerocracy/judges-action/pull/3421) | Exercise merged pull request decisions through the GitHub HTTP interface | **merged** |
| [#3420](https://github.com/zerocracy/judges-action/pull/3420) | Exercise review recording and transport failures through the loopback GitHub server | **merged** |
| [#3419](https://github.com/zerocracy/judges-action/pull/3419) | Exercise deliverables metric requests through the loopback GitHub server | **merged** |
| [#3418](https://github.com/zerocracy/judges-action/pull/3418) | Exercise pull request metrics through the loopback GitHub server | **merged** |
| [#3417](https://github.com/zerocracy/judges-action/pull/3417) | Exercise issue backfill searches through the loopback GitHub server | **merged** |
| [#3416](https://github.com/zerocracy/judges-action/pull/3416) | Exercise repository mask expansion through the loopback GitHub server | **merged** |
| [#3415](https://github.com/zerocracy/judges-action/pull/3415) | Exercise GitHub search transport failures and secondary rate limits over HTTP | **merged** |
| [#3414](https://github.com/zerocracy/judges-action/pull/3414) | Verify issue type timeline requests and GraphQL node identifiers | **merged** |
| [#3413](https://github.com/zerocracy/judges-action/pull/3413) | Exercise historical review-comment backfills over HTTP | **merged** |
| [#3412](https://github.com/zerocracy/judges-action/pull/3412) | Verify missing pull recovery across successive HTTP scans | **merged** |
| [#3411](https://github.com/zerocracy/judges-action/pull/3411) | Verify issue closure and label timelines through the local GitHub API | **merged** |
| [#3410](https://github.com/zerocracy/judges-action/pull/3410) | Verify review facts when the pull request omits activity counts | **merged** |
| [#3409](https://github.com/zerocracy/judges-action/pull/3409) | Exercise milestone discovery and lookup failures over HTTP | **merged** |
| [#3408](https://github.com/zerocracy/judges-action/pull/3408) | Verify issue assignment lookups over the local GitHub API | **merged** |
| [#3407](https://github.com/zerocracy/judges-action/pull/3407) | Exercise label attachment timelines through the local GitHub server | **merged** |
| [#3406](https://github.com/zerocracy/judges-action/pull/3406) | Verify which issue timelines the unassignment judge polls | **merged** |
| [#3405](https://github.com/zerocracy/judges-action/pull/3405) | Exercise pull closure corrections and transport timeouts over HTTP | open |
| [#3404](https://github.com/zerocracy/judges-action/pull/3404) | Verify missing and forbidden user lookups through HTTP | **merged** |
| [#3403](https://github.com/zerocracy/judges-action/pull/3403) | Verify latest issue discovery and cursor updates through HTTP | **merged** |
| [#3402](https://github.com/zerocracy/judges-action/pull/3402) | Verify earliest issue discovery through the local GitHub server | **merged** |
| [#3401](https://github.com/zerocracy/judges-action/pull/3401) | Exercise repository cleanup decisions through the local GitHub server | **merged** |
| [#3400](https://github.com/zerocracy/judges-action/pull/3400) | Verify revival retry schedules through the local GitHub server | **merged** |
| [#3399](https://github.com/zerocracy/judges-action/pull/3399) | Exercise pull-opening lookup failures through the local GitHub server | **merged** |
| [#3398](https://github.com/zerocracy/judges-action/pull/3398) | Verify closed pull review counts through the local GitHub server | **merged** |
| [#3397](https://github.com/zerocracy/judges-action/pull/3397) | Verify the milestone judge handles a missing repository over HTTP | **merged** |
| [#3396](https://github.com/zerocracy/judges-action/pull/3396) | Exercise repeated scans of a missing repository through FakeGithub | **merged** |
| [#3395](https://github.com/zerocracy/judges-action/pull/3395) | Exercise release authorship with the local GitHub server | **merged** |
| [#3394](https://github.com/zerocracy/judges-action/pull/3394) | Verify user classification after a repository disappears over local HTTP | **merged** |
| [#3393](https://github.com/zerocracy/judges-action/pull/3393) | Exercise duplicate issue closure on the local GitHub server | **merged** |
| [#3392](https://github.com/zerocracy/judges-action/pull/3392) | Validate action time limits before requesting or modifying the factbase | open |
| [#3387](https://github.com/zerocracy/judges-action/pull/3387) | #3386 Avoid rescanning every saved QoS window for each gap | **merged** |
| [#3386](https://github.com/zerocracy/judges-action/issues/3386) | Sparse coverage histories are rescanned once per missing interval | closed |
| [#3385](https://github.com/zerocracy/judges-action/pull/3385) | #3384 Stop the event uniqueness scan at the second match | **merged** |
| [#3384](https://github.com/zerocracy/judges-action/issues/3384) | The GitHub event uniqueness check scans the remaining factbase after a duplicate is established | closed |
| [#3382](https://github.com/zerocracy/judges-action/pull/3382) | #3381 Link published run metadata and summaries to the producing workflow attempt | **merged** |
| [#3381](https://github.com/zerocracy/judges-action/issues/3381) | A rerun silently changes which attempt is opened from historical run metadata and the earlier job summary | closed |
| [#3380](https://github.com/zerocracy/judges-action/pull/3380) | #3379 Discover the calling repository’s configuration in the shared YAML check | **merged** |
| [#3379](https://github.com/zerocracy/judges-action/issues/3379) | Calling the reusable YAML check fails in repositories that use yamllint defaults | closed |
| [#3378](https://github.com/zerocracy/judges-action/pull/3378) | #3377 Recover elapsed build time from completed jobs when workflow usage is unavailable | **merged** |
| [#3377](https://github.com/zerocracy/judges-action/issues/3377) | The build metrics discard completed workflows when the retiring run-usage service is unavailable | closed |
| [#3376](https://github.com/zerocracy/judges-action/pull/3376) | #3375 Exclude review activity recorded after a quality window ended | **merged** |
| [#3375](https://github.com/zerocracy/judges-action/issues/3375) | Historical review metrics increase when later reviews or code comments are added to an already merged pull | closed |
| [#3374](https://github.com/zerocracy/judges-action/pull/3374) | #3373 Sum repository backlogs for each sampled project day | **merged** |
| [#3373](https://github.com/zerocracy/judges-action/issues/3373) | Backlog samples average the repositories separately instead of measuring the whole project per day | closed |
| [#3372](https://github.com/zerocracy/judges-action/pull/3372) | #3371 Let the example run with the built-in GitHub token when the optional PAT is absent | **merged** |
| [#3371](https://github.com/zerocracy/judges-action/issues/3371) | The example workflow stops in judges-action when the optional personal access token is absent | closed |
| [#3370](https://github.com/zerocracy/judges-action/pull/3370) | #3369 Restore the actor of the recorded closure when a ticket was reopened | **merged** |
| [#3369](https://github.com/zerocracy/judges-action/issues/3369) | fix-missing-who credits a later closer when an issue or pull has been reopened | closed |
| [#3368](https://github.com/zerocracy/judges-action/pull/3368) | #3367 Keep a pull request out of the recovered issue openings | **merged** |
| [#3367](https://github.com/zerocracy/judges-action/issues/3367) | A label fact for a pull request makes issue-was-opened record it as an ordinary issue | closed |
| [#3366](https://github.com/zerocracy/judges-action/pull/3366) | #3365 Keep counting submitted reviews when the GraphQL repository is missing | **merged** |
| [#3365](https://github.com/zerocracy/judges-action/issues/3365) | A missing GraphQL repository aborts submitted review counts for readable repositories | closed |
| [#3364](https://github.com/zerocracy/judges-action/pull/3364) | #3363 Select a reviewer's effective approval at pull closure | **merged** |
| [#3363](https://github.com/zerocracy/judges-action/issues/3363) | A later changes request by the same reviewer leaves their previous approval eligible at merge time | closed |
| [#3362](https://github.com/zerocracy/judges-action/pull/3362) | #3361 Return the initialized test factbase name to shell command substitution | **merged** |
| [#3361](https://github.com/zerocracy/judges-action/issues/3361) | setup_test_env cannot return a name with its documented stdout call or preferred dest example | closed |
| [#3360](https://github.com/zerocracy/judges-action/pull/3360) | #3359 Record a confirmed merge without requiring the issue closer lookup | **merged** |
| [#3359](https://github.com/zerocracy/judges-action/issues/3359) | pull-was-merged drops a confirmed merge if the separate issue closer lookup is forbidden | closed |
| [#3358](https://github.com/zerocracy/judges-action/pull/3358) | Group pull request review suggestions from the shared comment listing | **merged** |
| [#3357](https://github.com/zerocracy/judges-action/pull/3357) | Report the result in the job summary without patching the workflow run | **merged** |
| [#3356](https://github.com/zerocracy/judges-action/pull/3356) | Measure an approval against the commit that was reviewed | **merged** |
| [#3355](https://github.com/zerocracy/judges-action/pull/3355) | Use a monotonic timer when procfs uptime is unavailable | **merged** |
| [#3354](https://github.com/zerocracy/judges-action/pull/3354) | Filter unneeded review events before requesting pull request details | **merged** |
| [#3353](https://github.com/zerocracy/judges-action/pull/3353) | Use the gems already installed by setup-ruby in CI | **merged** |
| [#3352](https://github.com/zerocracy/judges-action/pull/3352) | Record the base branch and both commit IDs when a pull request opens | **merged** |
| [#3351](https://github.com/zerocracy/judges-action/pull/3351) | Keep release-size metrics pending when pair comparisons exhaust the quota | **merged** |
| [#3350](https://github.com/zerocracy/judges-action/pull/3350) | Measure workflow success on the first attempt | open |
| [#3349](https://github.com/zerocracy/judges-action/pull/3349) | Update the README from a published stable release | **merged** |
| [#3348](https://github.com/zerocracy/judges-action/pull/3348) | Let callers select their own typos configuration file | **merged** |
| [#3347](https://github.com/zerocracy/judges-action/pull/3347) | Count files in repositories with truncated recursive trees | **merged** |
| [#3346](https://github.com/zerocracy/judges-action/pull/3346) | Use the correct primary quota for code and issue searches | **merged** |
| [#3345](https://github.com/zerocracy/judges-action/pull/3345) | Record the wait from pull opening to the first submitted review | **merged** |
| [#3344](https://github.com/zerocracy/judges-action/pull/3344) | Order release facts by their publication time | **merged** |
| [#3343](https://github.com/zerocracy/judges-action/pull/3343) | #3342 Preserve the pinned Docker base image when stamping a release | **merged** |
| [#3342](https://github.com/zerocracy/judges-action/issues/3342) | Release version stamping can replace digits in the pinned Docker base image digest | closed |
| [#3341](https://github.com/zerocracy/judges-action/pull/3341) | #3340 Preserve the workflow run ID in the initial Zerocracy run name | **merged** |
| [#3340](https://github.com/zerocracy/judges-action/issues/3340) | An unquoted YAML comment removes the run ID from the Zerocracy workflow title | closed |
| [#3339](https://github.com/zerocracy/judges-action/pull/3339) | #3089 Cover partial GitHub scan failures in the three judges named in #3089 | **merged** |
| [#3338](https://github.com/zerocracy/judges-action/pull/3338) | Exercise release intervals across paginated GitHub responses | **merged** |
| [#3337](https://github.com/zerocracy/judges-action/pull/3337) | Distinguish unreadable factbases from empty ones in the run summary | open |
| [#3336](https://github.com/zerocracy/judges-action/pull/3336) | Let contributors run their first measurement on demand | **merged** |
| [#3335](https://github.com/zerocracy/judges-action/pull/3335) | Show contributors how to run a single judge's local test packs | **merged** |
| [#3334](https://github.com/zerocracy/judges-action/pull/3334) | Show how to inspect the build measurements behind a report | **merged** |
| [#3333](https://github.com/zerocracy/judges-action/pull/3333) | Preserve fractional seconds in workflow repair times | **merged** |
| [#3332](https://github.com/zerocracy/judges-action/pull/3332) | #3331 Exclude builds explicitly linked to another pull on the same commit | **merged** |
| [#3331](https://github.com/zerocracy/judges-action/issues/3331) | Workflow runs linked to a different pull on the same head commit are counted as its builds | closed |
| [#3330](https://github.com/zerocracy/judges-action/pull/3330) | #3329 Refresh the displayed account handle when the GitHub login changes | **merged** |
| [#3329](https://github.com/zerocracy/judges-action/issues/3329) | A refreshed name fact still displays the old GitHub handle in its details | closed |
| [#3328](https://github.com/zerocracy/judges-action/pull/3328) | #3166 Migrate ten judge and metric test files to the local GitHub server | **merged** |
| [#3327](https://github.com/zerocracy/judges-action/pull/3327) | #3326 Bind expected fact values when assertions select matching records | **merged** |
| [#3326](https://github.com/zerocracy/judges-action/issues/3326) | SmartFactbase cannot select a type containing an apostrophe or accept a frozen offset time | closed |
| [#3325](https://github.com/zerocracy/judges-action/pull/3325) | #3324 Discard incomplete review counts when pagination cannot advance | **merged** |
| [#3324](https://github.com/zerocracy/judges-action/issues/3324) | A stalled GraphQL cursor repeatedly fetches the same page in the submitted-review total | closed |
| [#3323](https://github.com/zerocracy/judges-action/pull/3323) | #3322 Exclude buried label events from issue triage time | **merged** |
| [#3322](https://github.com/zerocracy/judges-action/issues/3322) | A tombstoned label replaces the first live triage event in QoS timing | closed |
| [#3321](https://github.com/zerocracy/judges-action/pull/3321) | #3320 Ignore future user and repository revival checks | open |
| [#3320](https://github.com/zerocracy/judges-action/issues/3320) | A recorded check after TODAY suppresses GitHub user and repository revival | open |
| [#3306](https://github.com/zerocracy/judges-action/pull/3306) | Ignore nonpositive stored windows when scheduling coverage | **merged** |
| [#3305](https://github.com/zerocracy/judges-action/pull/3305) | Reuse a release comparison for contributors and commit metrics | **merged** |
| [#3304](https://github.com/zerocracy/judges-action/pull/3304) | Reuse each owner listing across wildcard repository masks | **merged** |
| [#3303](https://github.com/zerocracy/judges-action/pull/3303) | Retry unavailable review comment counts without blocking other pulls | **merged** |
| [#3302](https://github.com/zerocracy/judges-action/pull/3302) | Skip undated assignment facts during unassignment checks | **merged** |
| [#3301](https://github.com/zerocracy/judges-action/pull/3301) | Compare GitHub releases with predecessors from the same source | **merged** |
| [#3300](https://github.com/zerocracy/judges-action/pull/3300) | Use the reported merger when repairing a pull closure | open |
| [#3299](https://github.com/zerocracy/judges-action/pull/3299) | Keep identified contributors when a release listing includes an anonymous contributor | **merged** |
| [#3298](https://github.com/zerocracy/judges-action/pull/3298) | Keep terrain snapshots inside the observation window | **merged** |
| [#3297](https://github.com/zerocracy/judges-action/pull/3297) | Keep churn metadata in a per-run temporary file | **merged** |
| [#3296](https://github.com/zerocracy/judges-action/pull/3296) | Skip comment role attribution when the pull author is unknown | **merged** |
| [#3295](https://github.com/zerocracy/judges-action/pull/3295) | Match the whole suggestion language in Markdown fences | **merged** |
| [#3294](https://github.com/zerocracy/judges-action/issues/3294) | Stored empty or inverted QoS windows suppress the next valid coverage interval | closed |
| [#3293](https://github.com/zerocracy/judges-action/issues/3293) | A release after the first one downloads the same commit comparison twice per event | closed |
| [#3292](https://github.com/zerocracy/judges-action/issues/3292) | Each wildcard mask for one owner fetches the same full repository listing again | closed |
| [#3291](https://github.com/zerocracy/judges-action/issues/3291) | A null review comment count aborts the repair of unrelated pull facts | closed |
| [#3290](https://github.com/zerocracy/judges-action/issues/3290) | An imported assignment without a timestamp stops unassignment checks for other issues | closed |
| [#3289](https://github.com/zerocracy/judges-action/issues/3289) | Release comparisons can use a tag from another source with the same repository ID | closed |
| [#3288](https://github.com/zerocracy/judges-action/issues/3288) | Repairing a closed-then-merged pull credits its earlier closer instead of the reported merger | open |
| [#3287](https://github.com/zerocracy/judges-action/issues/3287) | A contributor without a GitHub ID prevents the first release event from being recorded | closed |
| [#3286](https://github.com/zerocracy/judges-action/issues/3286) | A future terrain snapshot absorbs measurements when running for an earlier date | closed |
| [#3285](https://github.com/zerocracy/judges-action/issues/3285) | Local action runs overwrite churn.txt in the shared action directory | closed |
| [#3284](https://github.com/zerocracy/judges-action/issues/3284) | Comments are attributed to a missing pull author | closed |
| [#3283](https://github.com/zerocracy/judges-action/issues/3283) | Suggestion metrics count fenced code samples in unrelated languages starting with suggestion | closed |
| [#3282](https://github.com/zerocracy/judges-action/pull/3282) | Validate all input properties before filling a fact | **merged** |
| [#3280](https://github.com/zerocracy/judges-action/pull/3280) | Protect the factbase from a colliding SQLite cache path | **merged** |
| [#3279](https://github.com/zerocracy/judges-action/pull/3279) | Require regular files in the entry artifact assertions | **merged** |
| [#3278](https://github.com/zerocracy/judges-action/pull/3278) | Reject an invalid cycle count before pulling the factbase | **merged** |
| [#3277](https://github.com/zerocracy/judges-action/issues/3277) | fill_fact_by_hash keeps earlier properties when validation rejects a later property | closed |
| [#3276](https://github.com/zerocracy/judges-action/issues/3276) | A misspelled expected result lets a failed entry script pass its integration test | open |
| [#3275](https://github.com/zerocracy/judges-action/issues/3275) | Pointing sqlite-cache at the factbase replaces the pulled data with the HTTP cache | closed |
| [#3274](https://github.com/zerocracy/judges-action/issues/3274) | Entry tests accept a directory in place of a factbase or SQLite file | closed |
| [#3273](https://github.com/zerocracy/judges-action/issues/3273) | An invalid cycles input lets pull overwrite the local factbase before the action exits | closed |
| [#3269](https://github.com/zerocracy/judges-action/pull/3269) | #3268 Test QoD review counting across two pages of pull requests | **merged** |
| [#3268](https://github.com/zerocracy/judges-action/issues/3268) | The QoD review-count tests miss the second page of pull requests | closed |
| [#3267](https://github.com/zerocracy/judges-action/pull/3267) | #5 Track the full release tag of the issue title action | **merged** |
| [#3265](https://github.com/zerocracy/judges-action/issues/3265) | Backlog samples include issues outside the hours covered by the QoS fact | open |
| [#3264](https://github.com/zerocracy/judges-action/pull/3264) | #3263 Count human PR conversation participants in QoS | **merged** |
| [#3263](https://github.com/zerocracy/judges-action/issues/3263) | QoS misses a participant who comments on a merged PR without submitting a formal review | closed |
| [#3262](https://github.com/zerocracy/judges-action/pull/3262) | #3261 Accept factbase paths in hyphen-prefixed directories | **merged** |
| [#3261](https://github.com/zerocracy/judges-action/issues/3261) | A relative factbase path starting with a hyphenated directory aborts before the job name check | closed |
| [#3254](https://github.com/zerocracy/judges-action/pull/3254) | #2176: Report individual terrain metric failures in separate tests | **merged** |
| [#3253](https://github.com/zerocracy/judges-action/pull/3253) | #760: Exercise issue details and label events with FakeGithub | **merged** |
| [#3247](https://github.com/zerocracy/judges-action/pull/3247) | Explain unexpected terrain measurements in failing assertions | **merged** |
| [#3245](https://github.com/zerocracy/judges-action/pull/3245) | Check the first occurrence of each pattern within a shared log line | **merged** |
| [#3244](https://github.com/zerocracy/judges-action/pull/3244) | Lint both shell extensions watched by the Bashate workflow | **merged** |
| [#3243](https://github.com/zerocracy/judges-action/pull/3243) | Write the Docker image ID as part of the successful build | **merged** |
| [#3242](https://github.com/zerocracy/judges-action/pull/3242) | Fail negative log assertions when grep cannot read the log | **merged** |
| [#3241](https://github.com/zerocracy/judges-action/pull/3241) | Use the entry process status when checking an integration run | **merged** |
| [#3240](https://github.com/zerocracy/judges-action/issues/3240) | log_precedes accepts reversed patterns on the same log line | closed |
| [#3239](https://github.com/zerocracy/judges-action/issues/3239) | The README version updater rewrites unrelated owners and removes trailing Markdown | open |
| [#3238](https://github.com/zerocracy/judges-action/issues/3238) | Bashate reports success without checking .bash files that trigger its workflow | closed |
| [#3237](https://github.com/zerocracy/judges-action/issues/3237) | The Docker image marker can remain empty after the second Make build fails | closed |
| [#3236](https://github.com/zerocracy/judges-action/pull/3236) | #2181 Check restored issues independently of fact insertion order | **merged** |
| [#3235](https://github.com/zerocracy/judges-action/issues/3235) | log_not_contains passes when the integration log is missing | closed |
| [#3234](https://github.com/zerocracy/judges-action/issues/3234) | run_entry_script reports a failed entry as successful when pipefail is disabled | closed |
| [#3233](https://github.com/zerocracy/judges-action/pull/3233) | Discover metric scripts relative to the literal judge directory | **merged** |
| [#3232](https://github.com/zerocracy/judges-action/pull/3232) | Restore WebMock connection settings when a fake GitHub scope ends | **merged** |
| [#3231](https://github.com/zerocracy/judges-action/pull/3231) | Record successful empty metrics returned under a string key | **merged** |
| [#3230](https://github.com/zerocracy/judges-action/pull/3230) | Verify lost issue and pull discoveries mark stale facts and tombstones | **merged** |
| [#3229](https://github.com/zerocracy/judges-action/pull/3229) | Cover empty issue ranges, known openings, and new issue details | **merged** |
| [#3228](https://github.com/zerocracy/judges-action/pull/3228) | Exercise mixed, missing, and unavailable pull review threads | **merged** |
| [#3227](https://github.com/zerocracy/judges-action/pull/3227) | Skip enrichment for a pull closure already recorded in the factbase | **merged** |
| [#3226](https://github.com/zerocracy/judges-action/issues/3226) | Metric discovery silently skips scripts when the judge directory contains brackets | closed |
| [#3225](https://github.com/zerocracy/judges-action/issues/3225) | FakeGitHub discards caller WebMock host permissions when its block returns | closed |
| [#3224](https://github.com/zerocracy/judges-action/issues/3224) | Completed metrics with an empty string-keyed result run again on every cycle | closed |
| [#3223](https://github.com/zerocracy/judges-action/pull/3223) | #3166 Migrate four judge and workflow tests to the fake GitHub server | **merged** |
| [#3191](https://github.com/zerocracy/judges-action/pull/3191) | #2484: Test that find-all-issues, find-earliest-issue and find-latest-issue skip buried issues | **merged** |
| [#3190](https://github.com/zerocracy/judges-action/pull/3190) | #2485: Cover the stale branch path in five judges | **merged** |
| [#3184](https://github.com/zerocracy/judges-action/pull/3184) | #2732: Cover retirement of missing issues in six judges | **merged** |
| [#3183](https://github.com/zerocracy/judges-action/pull/3183) | #2483: Cover exhausted quota in cleanup and discovery judges | **merged** |
| [#3180](https://github.com/zerocracy/judges-action/pull/3180) | #2745: Remember failed revival checks for five days | **merged** |
| [#3179](https://github.com/zerocracy/judges-action/pull/3179) | #2494: Cover the changed-file count of recovered merged pulls | **merged** |
| [#3178](https://github.com/zerocracy/judges-action/pull/3178) | #2487: Cover the attributes recorded by GitHub events | **merged** |
| [#3177](https://github.com/zerocracy/judges-action/pull/3177) | #2493: Cover milestone source and descriptive details | **merged** |
| [#3176](https://github.com/zerocracy/judges-action/pull/3176) | #2491: Cover issue-opening details for existing and deleted authors | **merged** |
| [#3175](https://github.com/zerocracy/judges-action/pull/3175) | #2738: Cache user classifications within each judge run | **merged** |
| [#3174](https://github.com/zerocracy/judges-action/pull/3174) | #2492: Cover label event filtering and attachment time | **merged** |
| [#3173](https://github.com/zerocracy/judges-action/pull/3173) | #2349: pin the reusable workflow example to a release commit | **merged** |
| [#3138](https://github.com/zerocracy/judges-action/pull/3138) | #2845: leave terrain metrics pending after server errors | **merged** |
| [#3136](https://github.com/zerocracy/judges-action/pull/3136) | #2853: treat the shared ghost account as a missing author | **merged** |
| [#3135](https://github.com/zerocracy/judges-action/pull/3135) | #2852: verify the identity returned for a missing issue | **merged** |
| [#3134](https://github.com/zerocracy/judges-action/pull/3134) | #2934: verify processed pulls do not trigger another lookup | **merged** |
| [#3133](https://github.com/zerocracy/judges-action/pull/3133) | #2923: exercise the token trace in the masking regression | **merged** |
| [#3132](https://github.com/zerocracy/judges-action/pull/3132) | #3080: order parallel Make consumers before cleanup | **merged** |
| [#3130](https://github.com/zerocracy/judges-action/pull/3130) | Populate the default project name for valve operations | **merged** |

## zerocracy/pages-action

| | Title | State |
| --- | --- | --- |
| [#2031](https://github.com/zerocracy/pages-action/pull/2031) | #2030: Test the Pages URL when only one repository variable is present | open |
| [#2030](https://github.com/zerocracy/pages-action/issues/2030) | The Pages URL tests miss incomplete repository metadata | open |
| [#2029](https://github.com/zerocracy/pages-action/pull/2029) | #2028: Exercise the metric selector after replacing its chart | open |
| [#2028](https://github.com/zerocracy/pages-action/issues/2028) | The chart reuse test misses a selector that still queries a destroyed chart | open |
| [#2027](https://github.com/zerocracy/pages-action/pull/2027) | #2026: Separate the staged Vitals report from existing Markdown in the step summary | open |
| [#2026](https://github.com/zerocracy/pages-action/issues/2026) | The Vitals paragraph can run into a closing Markdown fence in the step summary | open |
| [#2025](https://github.com/zerocracy/pages-action/pull/2025) | #2024: Run the queued fade callbacks after the clipboard handler returns in the badge test | open |
| [#2024](https://github.com/zerocracy/pages-action/issues/2024) | The badge copy test accepts a checkmark removed before its fade completes | open |
| [#2023](https://github.com/zerocracy/pages-action/pull/2023) | #2022: Keep automatic factbase discovery case-sensitive under inherited Bash options | open |
| [#2022](https://github.com/zerocracy/pages-action/issues/2022) | Automatic factbase selection treats backup.FB as a second input under nocaseglob | open |
| [#2021](https://github.com/zerocracy/pages-action/pull/2021) | #2020: Check the contents of both HTML reports during Docker output verification | open |
| [#2020](https://github.com/zerocracy/pages-action/issues/2020) | Docker output verification accepts a Vitals page in place of the facts table and vice versa | open |
| [#2019](https://github.com/zerocracy/pages-action/pull/2019) | #2018: Check the output directory lock at each report rename | open |
| [#2018](https://github.com/zerocracy/pages-action/issues/2018) | Publisher tests still pass with a shared lock or an unlock before the renames | open |
| [#2017](https://github.com/zerocracy/pages-action/pull/2017) | #2016: Check when the existing age warning changes from one day to two | open |
| [#2016](https://github.com/zerocracy/pages-action/issues/2016) | The outdated warning test counts paragraphs but misses a frozen age or repeated rewrites | open |
| [#2015](https://github.com/zerocracy/pages-action/pull/2015) | #2014: Check the earliest timestamp across a year boundary within one second | open |
| [#2014](https://github.com/zerocracy/pages-action/issues/2014) | The z:when tests miss a change of calendar day when fractions of a second are lost | open |
| [#2013](https://github.com/zerocracy/pages-action/pull/2013) | #2012: Check that only HR policy formulas appear in the bylaws | open |
| [#2012](https://github.com/zerocracy/pages-action/issues/2012) | The add-bylaws-html fixture accepts rules from outside the HR policy | open |
| [#2010](https://github.com/zerocracy/pages-action/pull/2010) | #2009: Skip incompatible award and reason fields when copying logins | open |
| [#2009](https://github.com/zerocracy/pages-action/issues/2009) | An award with no reason stops copy-who-names before it reaches valid recipients | open |
| [#2008](https://github.com/zerocracy/pages-action/pull/2008) | #2007: Protect unrelated facts when removing stale earned-value indices | open |
| [#2007](https://github.com/zerocracy/pages-action/issues/2007) | Clearing a cached index in index-eva can delete a note with the same ID | open |
| [#2006](https://github.com/zerocracy/pages-action/pull/2006) | #2005: Check what happens to cached repository details when the name disappears | open |
| [#2005](https://github.com/zerocracy/pages-action/issues/2005) | The copy-repo-names test for a missing name misses cached records and empty strings | open |
| [#2002](https://github.com/zerocracy/pages-action/pull/2002) | #2001: Install Node 26 before Rultor runs Make | **merged** |
| [#2001](https://github.com/zerocracy/pages-action/issues/2001) | Rultor installs Node 18 and fails to start Stylelint during merges and releases | closed |
| [#1999](https://github.com/zerocracy/pages-action/pull/1999) | #1998: Check a date-only correction to the latest assessment across three report runs | open |
| [#1998](https://github.com/zerocracy/pages-action/issues/1998) | The latest-assessment tests miss a corrected date when the report text and count stay the same | open |
| [#1997](https://github.com/zerocracy/pages-action/pull/1997) | #1996: Test independent composite baselines for service and delivery | open |
| [#1996](https://github.com/zerocracy/pages-action/issues/1996) | The normalization tests pass when service and delivery composites share a baseline | open |
| [#1995](https://github.com/zerocracy/pages-action/pull/1995) | #1994: Keep recorded logins intact when testing new awards and reconciliations | open |
| [#1994](https://github.com/zerocracy/pages-action/issues/1994) | The copy-who-names tests miss a second login appended to an already credited recipient | open |
| [#1992](https://github.com/zerocracy/pages-action/pull/1992) | #1991: Route each Vitals checkbox to its own chart in the renderer test | open |
| [#1991](https://github.com/zerocracy/pages-action/issues/1991) | The renderer tests let three Vitals charts share the first line selector | open |
| [#1990](https://github.com/zerocracy/pages-action/pull/1990) | #1989: Check report ages on both sides of a leap day anniversary | open |
| [#1989](https://github.com/zerocracy/pages-action/issues/1989) | A 365-day shortcut for report ages passes the tests even across a leap day | open |
| [#1988](https://github.com/zerocracy/pages-action/pull/1988) | #1987: Check each earned value index before and after the other input arrives | open |
| [#1987](https://github.com/zerocracy/pages-action/issues/1987) | The index-eva tests allow a missing plan to suppress the cost performance index | open |
| [#1985](https://github.com/zerocracy/pages-action/pull/1985) | #1984: Check both signs of small relative changes in counts and sample means | open |
| [#1984](https://github.com/zerocracy/pages-action/issues/1984) | The normalization tests miss nonzero changes that vanish when a ratio is rounded too soon | open |
| [#1983](https://github.com/zerocracy/pages-action/pull/1983) | #1982: Keep either optional repository field through a partial metadata refresh | open |
| [#1982](https://github.com/zerocracy/pages-action/issues/1982) | The repository refresh tests miss a lost description when the language is absent | open |
| [#1981](https://github.com/zerocracy/pages-action/pull/1981) | #1980: Check the report age warning across time zones | open |
| [#1980](https://github.com/zerocracy/pages-action/issues/1980) | The outdated warning tests miss a browser interpreting a report time in its own zone | open |
| [#1979](https://github.com/zerocracy/pages-action/pull/1979) | #1978: Check that the assessment refresh repairs duplicate rows and surplus text | **merged** |
| [#1978](https://github.com/zerocracy/pages-action/issues/1978) | The assessment refresh tests miss extra summaries and extra text on a current summary | closed |
| [#1977](https://github.com/zerocracy/pages-action/pull/1977) | #1976: Exercise both publication outcomes for repeated -vitals suffixes | **merged** |
| [#1976](https://github.com/zerocracy/pages-action/issues/1976) | The publication tests cannot distinguish removing one -vitals suffix from removing all of them | closed |
| [#1975](https://github.com/zerocracy/pages-action/pull/1975) | #1974: Check that job summaries ignore metadata in the report body | **merged** |
| [#1974](https://github.com/zerocracy/pages-action/issues/1974) | The job summary tests miss metadata from the body of a report | closed |
| [#1966](https://github.com/zerocracy/pages-action/pull/1966) | #1965 Check the stale report warning across two timer ticks | **merged** |
| [#1965](https://github.com/zerocracy/pages-action/issues/1965) | An open report can stop warning about its age without failing the tests | closed |
| [#1964](https://github.com/zerocracy/pages-action/pull/1964) | #1963 Allow five more minutes for the full Make job | **merged** |
| [#1963](https://github.com/zerocracy/pages-action/issues/1963) | The Make job can time out even after the final make step passes | closed |
| [#1961](https://github.com/zerocracy/pages-action/pull/1961) | #1960 Keep the calendar date when a repository update has no time of day | **merged** |
| [#1960](https://github.com/zerocracy/pages-action/issues/1960) | A repository update known only by day is shown as an exact number of hours ago | closed |
| [#1959](https://github.com/zerocracy/pages-action/pull/1959) | #1958 Detach the Qo line selector and checkbox when a chart is destroyed | **merged** |
| [#1958](https://github.com/zerocracy/pages-action/issues/1958) | Reusing a Qo chart leaves its line controls bound to the destroyed instance | closed |
| [#1957](https://github.com/zerocracy/pages-action/pull/1957) | #1956 Recognize Unicode whitespace when selecting contributor names and assessment text | **merged** |
| [#1956](https://github.com/zerocracy/pages-action/issues/1956) | A nonbreaking space can replace a contributor name or the latest assessment | closed |
| [#1955](https://github.com/zerocracy/pages-action/pull/1955) | #1954 Trim imported repository names before sorting and linking them in Vitals | **merged** |
| [#1954](https://github.com/zerocracy/pages-action/issues/1954) | Vitals builds broken GitHub paths for repository names with surrounding whitespace | closed |
| [#1953](https://github.com/zerocracy/pages-action/pull/1953) | #1952 Name award links with their visible recipient and reason | **merged** |
| [#1952](https://github.com/zerocracy/pages-action/issues/1952) | Different award sources have the same link name when amounts repeat | closed |
| [#1951](https://github.com/zerocracy/pages-action/pull/1951) | #1950 Look up historical Pay awards by recipient in both balance calculations | open |
| [#1950](https://github.com/zerocracy/pages-action/issues/1950) | Pay compares unrelated old awards again for each reconciled account | open |
| [#1949](https://github.com/zerocracy/pages-action/pull/1949) | #1948 Group login-only awards and balances by the unpadded recipient name | **merged** |
| [#1948](https://github.com/zerocracy/pages-action/issues/1948) | Imported login-only awards split one recipient into several Pay rows | closed |
| [#1947](https://github.com/zerocracy/pages-action/pull/1947) | #1946 Filter out unrelated facts before reading dates for the award average | **merged** |
| [#1946](https://github.com/zerocracy/pages-action/issues/1946) | Badge and Vitals averages parse timestamps for every unrelated event | closed |
| [#1945](https://github.com/zerocracy/pages-action/pull/1945) | #1944 Keep the last update visible on repositories restored from Factbase JSON | open |
| [#1944](https://github.com/zerocracy/pages-action/issues/1944) | A cached repository loses its update date after a JSON round trip | open |
| [#1943](https://github.com/zerocracy/pages-action/pull/1943) | #1942 Leave imported recipient dates intact when enriching contributor names | **merged** |
| [#1942](https://github.com/zerocracy/pages-action/issues/1942) | An award with an imported date blocks login enrichment for later recipients | closed |
| [#1941](https://github.com/zerocracy/pages-action/pull/1941) | #1940 Keep finite terrain readings when later samples contain non-finite floats | **merged** |
| [#1940](https://github.com/zerocracy/pages-action/issues/1940) | The terrain table replaces a measured value with NaN or Infinity | closed |
| [#1939](https://github.com/zerocracy/pages-action/pull/1939) | #1938 Compute report week boundaries once for the weekly cells | **merged** |
| [#1938](https://github.com/zerocracy/pages-action/issues/1938) | An eight-award report computes the same four Monday dates 100 times | closed |
| [#1937](https://github.com/zerocracy/pages-action/pull/1937) | #1936 Index writable EVA measurements after imported date histories | **merged** |
| [#1936](https://github.com/zerocracy/pages-action/issues/1936) | An imported EVA timestamp stops both index passes for later observations | closed |
| [#1935](https://github.com/zerocracy/pages-action/pull/1935) | #1934 Keep a known contributor profile when its last named award leaves the window | **merged** |
| [#1934](https://github.com/zerocracy/pages-action/issues/1934) | An account loses its profile when its only named award rolls out of Run | closed |
| [#1933](https://github.com/zerocracy/pages-action/pull/1933) | #1932 Order and copy imported contributor logins as text | open |
| [#1932](https://github.com/zerocracy/pages-action/issues/1932) | A digits-only login interrupts name lookup for other contributors | open |
| [#1931](https://github.com/zerocracy/pages-action/pull/1931) | #1930 Read Factbase JSON timestamps and calendar dates in Vitals and the badge | **merged** |
| [#1930](https://github.com/zerocracy/pages-action/issues/1930) | Reimporting Factbase JSON dates stops the Vitals and badge transforms | closed |
| [#1929](https://github.com/zerocracy/pages-action/pull/1929) | #1928 Read whole point amounts exported as floats in the Awards table | open |
| [#1928](https://github.com/zerocracy/pages-action/issues/1928) | Whole points stored as floats stop Vitals while rendering Pay or award details | open |
| [#1927](https://github.com/zerocracy/pages-action/pull/1927) | #1926 Resolve simultaneous EVA observations by numeric fact ID in both outputs | open |
| [#1926](https://github.com/zerocracy/pages-action/issues/1926) | Reordering identified earned-value observations reverses the reported performance | open |
| [#1922](https://github.com/zerocracy/pages-action/pull/1922) | #1921 Run the Nu HTML Checker locally when W3C redirects to an incident | **merged** |
| [#1921](https://github.com/zerocracy/pages-action/issues/1921) | The W3C outage redirect breaks the Vitals HTML check before it can validate the report | closed |
| [#1920](https://github.com/zerocracy/pages-action/pull/1920) | #1919 Check sticky directory ownership before replacing a report | **merged** |
| [#1919](https://github.com/zerocracy/pages-action/issues/1919) | A sticky output directory can leave a partially replaced report after a permission error | closed |
| [#1918](https://github.com/zerocracy/pages-action/pull/1918) | #1917 Show unattributed awards in the weekly rows and Run total | open |
| [#1917](https://github.com/zerocracy/pages-action/issues/1917) | Awards with neither an account ID nor a login count in Total but disappear from the rows | open |
| [#1916](https://github.com/zerocracy/pages-action/pull/1916) | #1915 Resolve simultaneous award logins in the same order as identity records | open |
| [#1915](https://github.com/zerocracy/pages-action/issues/1915) | Reversing an award import changes the profile for the same account | open |
| [#1914](https://github.com/zerocracy/pages-action/pull/1914) | #1913 Close Markdown images in bylaws before inserting them into the XML report | **merged** |
| [#1913](https://github.com/zerocracy/pages-action/issues/1913) | A Markdown image in a bylaw breaks XPath checks on the published Vitals page | closed |
| [#1912](https://github.com/zerocracy/pages-action/pull/1912) | #1911 Read compact ISO offsets on imported facts in the Vitals and badge stylesheets | **merged** |
| [#1911](https://github.com/zerocracy/pages-action/issues/1911) | A quoted award time with a compact ISO offset stops the Vitals render | closed |
| [#1910](https://github.com/zerocracy/pages-action/pull/1910) | #1909 Use UTC for reconciliation cutoffs without a time zone | open |
| [#1909](https://github.com/zerocracy/pages-action/issues/1909) | The renderer's time zone changes Pay for the same reconciliation | open |
| [#1908](https://github.com/zerocracy/pages-action/pull/1908) | #1907 Render one cached snapshot per repository when a refresh cannot finish | open |
| [#1907](https://github.com/zerocracy/pages-action/issues/1907) | An interrupted metadata refresh lists a renamed repository twice in Vitals | open |
| [#1906](https://github.com/zerocracy/pages-action/pull/1906) | #1905 Trim imported account logins before copying them or rendering profile links | **merged** |
| [#1905](https://github.com/zerocracy/pages-action/issues/1905) | Padding in an imported account identity breaks the Awards profile and avatar links | closed |
| [#1904](https://github.com/zerocracy/pages-action/pull/1904) | #1903 Use the configured HR running score window for the Awards table | open |
| [#1903](https://github.com/zerocracy/pages-action/issues/1903) | The Awards table ignores the HR running score window declared by FBE | open |
| [#1902](https://github.com/zerocracy/pages-action/pull/1902) | #1901 Keep overlapping entry checks from clearing each other's working files | open |
| [#1901](https://github.com/zerocracy/pages-action/issues/1901) | Starting another entry check removes the active test's files and replaces its failure log | open |
| [#1900](https://github.com/zerocracy/pages-action/pull/1900) | #1899 Count awards through the report cutoff in the empty-window message | **merged** |
| [#1899](https://github.com/zerocracy/pages-action/issues/1899) | The empty Awards section counts awards made after the report cutoff | closed |
| [#1898](https://github.com/zerocracy/pages-action/pull/1898) | #1897 Limit the W3C validator's live HTTP access to its own test | **merged** |
| [#1897](https://github.com/zerocracy/pages-action/issues/1897) | Skipping the W3C check leaves live HTTP enabled for later tests | closed |
| [#1896](https://github.com/zerocracy/pages-action/pull/1896) | #1895 Diagnose fixture names that shadow another fixture's XPath checks | **merged** |
| [#1895](https://github.com/zerocracy/pages-action/issues/1895) | Make silently skips XPath checks when one fixture name matches another fixture's Vitals page | closed |
| [#1894](https://github.com/zerocracy/pages-action/pull/1894) | #1893 Publish the six named report artifacts and leave print caches in staging | open |
| [#1893](https://github.com/zerocracy/pages-action/issues/1893) | Pages publishes five Judges cache files and overwrites an existing key with a custom JUDGES command | open |
| [#1891](https://github.com/zerocracy/pages-action/pull/1891) | #1890 Derive the latest assessment and its count from active sources | open |
| [#1890](https://github.com/zerocracy/pages-action/issues/1890) | Withdrawing the newest assessment leaves its text and count in Vitals | open |
| [#1889](https://github.com/zerocracy/pages-action/pull/1889) | #1888 Read report timestamps without an offset as UTC | **merged** |
| [#1888](https://github.com/zerocracy/pages-action/issues/1888) | The same cached repository update is in the past in UTC and in the future in Los Angeles | closed |
| [#1887](https://github.com/zerocracy/pages-action/pull/1887) | #1886 Use imported observations as read-only metric baselines | open |
| [#1886](https://github.com/zerocracy/pages-action/issues/1886) | An imported metric history can abort normalization before later measurements are updated | open |
| [#1885](https://github.com/zerocracy/pages-action/pull/1885) | #1884 Match imported account IDs without rewriting incompatible recipient facts | open |
| [#1884](https://github.com/zerocracy/pages-action/issues/1884) | An imported account number can leave a stale login and abort reconciliation enrichment | open |
| [#1883](https://github.com/zerocracy/pages-action/pull/1883) | #1882 Render independent HR rules in a stable order | open |
| [#1882](https://github.com/zerocracy/pages-action/issues/1882) | Reimporting the same HR rules in a different order replaces the bylaws fact | open |
| [#1880](https://github.com/zerocracy/pages-action/pull/1880) | #1879 Prepare the step summary from the staged Vitals report | **merged** |
| [#1879](https://github.com/zerocracy/pages-action/issues/1879) | A completed run can announce the figures from a later publication | closed |
| [#1878](https://github.com/zerocracy/pages-action/pull/1878) | #1877 Run entry fixtures independently of caller-supplied action inputs | **merged** |
| [#1877](https://github.com/zerocracy/pages-action/issues/1877) | An exported factbase input changes what the entry fixtures exercise | closed |
| [#1876](https://github.com/zerocracy/pages-action/pull/1876) | #1875 Compare imported assessment dates as instants at the report cutoff | open |
| [#1875](https://github.com/zerocracy/pages-action/issues/1875) | A quoted assessment timestamp aborts enrichment at the report cutoff | open |
| [#1874](https://github.com/zerocracy/pages-action/pull/1874) | #1873 Keep the first occurrence of each nonempty dump column | **merged** |
| [#1873](https://github.com/zerocracy/pages-action/issues/1873) | Combined property lists add blank and repeated columns to the HTML dump | closed |
| [#1872](https://github.com/zerocracy/pages-action/pull/1872) | #1871 Assign terrain observations to their week in one pass | open |
| [#1871](https://github.com/zerocracy/pages-action/issues/1871) | Building the terrain table repeats the full date filter for every weekly column | open |
| [#1870](https://github.com/zerocracy/pages-action/pull/1870) | #1869 Group measurements by name after ordering each chart week once | open |
| [#1869](https://github.com/zerocracy/pages-action/issues/1869) | Preparing each weekly chart series scans the other metrics again | open |
| [#1868](https://github.com/zerocracy/pages-action/pull/1868) | #1867 Reuse the reconciliation and award selections across weekly columns | open |
| [#1867](https://github.com/zerocracy/pages-action/issues/1867) | Rendering weekly awards repeatedly scans the entire report for payouts | open |
| [#1866](https://github.com/zerocracy/pages-action/pull/1866) | #1865 Keep judge coverage within the source file when wrapping a lambda | **merged** |
| [#1865](https://github.com/zerocracy/pages-action/issues/1865) | Compiling a judge reports coverage beyond the end of the file | closed |
| [#1864](https://github.com/zerocracy/pages-action/pull/1864) | #1863 Check the JSON and YAML snapshots against each other during Docker verification | open |
| [#1863](https://github.com/zerocracy/pages-action/issues/1863) | Docker verification accepts contradictory JSON and YAML snapshots | open |
| [#1862](https://github.com/zerocracy/pages-action/pull/1862) | #1861 Handle cancellation while the Judges executable reports its version | **merged** |
| [#1861](https://github.com/zerocracy/pages-action/issues/1861) | Cancelling the first Judges invocation leaves the version command running | closed |
| [#1860](https://github.com/zerocracy/pages-action/pull/1860) | #1859 Keep source facts when bylaws and repository details share their IDs | open |
| [#1859](https://github.com/zerocracy/pages-action/issues/1859) | Regenerating bylaws and repository details can remove the source facts | open |
| [#1858](https://github.com/zerocracy/pages-action/pull/1858) | #1857 Order imported account names by instant alongside native Factbase times | open |
| [#1857](https://github.com/zerocracy/pages-action/issues/1857) | A login history with both ISO strings and native times stops copy-who-names | open |
| [#1856](https://github.com/zerocracy/pages-action/pull/1856) | #1855 Escape URI delimiters in the Saxon test import path | **merged** |
| [#1855](https://github.com/zerocracy/pages-action/issues/1855) | Saxon treats the hash in a checkout path as an XSLT fragment | closed |
| [#1854](https://github.com/zerocracy/pages-action/pull/1854) | #1853 Use the report cutoff consistently for assessment selection | **merged** |
| [#1853](https://github.com/zerocracy/pages-action/issues/1853) | A second spelling of the today option brings future assessments into historical reports | closed |
| [#1852](https://github.com/zerocracy/pages-action/pull/1852) | #1851 Withdraw a cached ratio when its measurement becomes unusable | open |
| [#1851](https://github.com/zerocracy/pages-action/issues/1851) | After an average becomes unavailable the QoS chart keeps both the old ratio and its replacement | open |
| [#1850](https://github.com/zerocracy/pages-action/pull/1850) | #1849 Measure compiled judge coverage when running tests with --no-cov | **merged** |
| [#1849](https://github.com/zerocracy/pages-action/issues/1849) | The compiled judge regression crashes when running tests with --no-cov | closed |
| [#1848](https://github.com/zerocracy/pages-action/pull/1848) | #1847 Run the real publisher in the input collision tests | **merged** |
| [#1847](https://github.com/zerocracy/pages-action/issues/1847) | The collision fixture cannot find makes/publish.rb on master | closed |
| [#1843](https://github.com/zerocracy/pages-action/pull/1843) | #1842 Keep factbase discovery and publication independent of inherited Bash glob settings | **merged** |
| [#1842](https://github.com/zerocracy/pages-action/issues/1842) | An inherited Bash option can leave the output directory empty after a successful render | closed |
| [#1841](https://github.com/zerocracy/pages-action/pull/1841) | #1840 Honor GitHub boolean spellings for adless and verbose reports | **merged** |
| [#1840](https://github.com/zerocracy/pages-action/issues/1840) | Using adless with the quoted value True still publishes the Zerocracy logo | closed |
| [#1839](https://github.com/zerocracy/pages-action/pull/1839) | #1838 Recalculate Vitals from active measurements when the baseline changes | open |
| [#1838](https://github.com/zerocracy/pages-action/issues/1838) | Retiring the first QoS measurement leaves Vitals reporting +650% instead of +50% | open |
| [#1837](https://github.com/zerocracy/pages-action/pull/1837) | #1836 Roll back an assessment refresh that would remove other facts | **merged** |
| [#1836](https://github.com/zerocracy/pages-action/issues/1836) | Refreshing the assessment summary removes a source fact with a shared ID | closed |
| [#1834](https://github.com/zerocracy/pages-action/pull/1834) | #1833 Isolate renderer JAR transfers across overlapping Make runs | open |
| [#1833](https://github.com/zerocracy/pages-action/issues/1833) | Overlapping Make runs can remove a renderer JAR that finished downloading | open |
| [#1832](https://github.com/zerocracy/pages-action/pull/1832) | #1831 Retry an unfinished local report render on the next Make run | **merged** |
| [#1831](https://github.com/zerocracy/pages-action/issues/1831) | Make can report success on a retry while keeping the previous Vitals page | closed |
| [#1830](https://github.com/zerocracy/pages-action/pull/1830) | #1829 Read unzoned fact timestamps as UTC before comparing observations | open |
| [#1829](https://github.com/zerocracy/pages-action/issues/1829) | The same badge reports different averages depending on the renderer time zone | open |
| [#1828](https://github.com/zerocracy/pages-action/pull/1828) | #1827 Keep generated test fixtures out of the CI step summary | **merged** |
| [#1827](https://github.com/zerocracy/pages-action/issues/1827) | Make adds test fixture statistics to the GitHub Actions step summary | closed |
| [#1826](https://github.com/zerocracy/pages-action/pull/1826) | #1825 Withdraw a cached EVA index when its denominator becomes zero | **merged** |
| [#1825](https://github.com/zerocracy/pages-action/issues/1825) | An earned-value chart keeps the old index after a denominator becomes zero | closed |
| [#1824](https://github.com/zerocracy/pages-action/pull/1824) | #1823 Limit the README release edit to numeric Zerocracy action references | open |
| [#1823](https://github.com/zerocracy/pages-action/issues/1823) | The release workflow rewrites unrelated README examples and drops inline notes | open |
| [#1822](https://github.com/zerocracy/pages-action/pull/1822) | #1821 Report badge copy failures that happen before a promise is returned | **merged** |
| [#1821](https://github.com/zerocracy/pages-action/issues/1821) | The badge copy button can fail silently before a clipboard promise exists | closed |
| [#1820](https://github.com/zerocracy/pages-action/pull/1820) | #1819 Validate cached repository update dates before rendering relative times | **merged** |
| [#1819](https://github.com/zerocracy/pages-action/issues/1819) | An invalid repository update date can turn February 30 into a March timestamp | closed |
| [#1818](https://github.com/zerocracy/pages-action/pull/1818) | #1817 Scale the score and label together when resizing an SVG badge | **merged** |
| [#1817](https://github.com/zerocracy/pages-action/issues/1817) | Resizing the inline SVG badge can cut off the score | closed |
| [#1816](https://github.com/zerocracy/pages-action/pull/1816) | #1815 Respect repository retirement markers during refresh and rendering | open |
| [#1815](https://github.com/zerocracy/pages-action/issues/1815) | Vitals refreshes and displays repositories already marked stale | open |
| [#1814](https://github.com/zerocracy/pages-action/pull/1814) | #1813 Stabilize weekly QoS and QoD chart values when observation times tie | **merged** |
| [#1813](https://github.com/zerocracy/pages-action/issues/1813) | Reordering simultaneous QoS measurements changes the weekly chart | closed |
| [#1812](https://github.com/zerocracy/pages-action/pull/1812) | #1811 Replace the normalized sample and its average in one Factbase write | **merged** |
| [#1811](https://github.com/zerocracy/pages-action/issues/1811) | A rejected switch to an average leaves the stored QoS measurements changed | closed |
| [#1810](https://github.com/zerocracy/pages-action/pull/1810) | #1809 Include commented award formulas in the published bylaws | **merged** |
| [#1809](https://github.com/zerocracy/pages-action/issues/1809) | Vitals omits active award formulas that start with Factbase comments | closed |
| [#1808](https://github.com/zerocracy/pages-action/pull/1808) | #1807 Check the NodeSource download before running the setup script | open |
| [#1807](https://github.com/zerocracy/pages-action/issues/1807) | The image build accepts HTTP error responses as the NodeSource setup script | open |
| [#1806](https://github.com/zerocracy/pages-action/pull/1806) | #1805 Use the login fallback for blank award account IDs | open |
| [#1805](https://github.com/zerocracy/pages-action/issues/1805) | Blank account IDs drop named awards and hide their payable balances | open |
| [#1804](https://github.com/zerocracy/pages-action/pull/1804) | #1803 Resolve contributor profile names at the report cutoff | **merged** |
| [#1803](https://github.com/zerocracy/pages-action/issues/1803) | A historical awards report uses GitHub logins learned after its cutoff | closed |
| [#1802](https://github.com/zerocracy/pages-action/pull/1802) | #1801 Select the same reconciliation balance after a change in fact order | open |
| [#1801](https://github.com/zerocracy/pages-action/issues/1801) | Reordering simultaneous reconciliations in XML changes the Pay column | open |
| [#1799](https://github.com/zerocracy/pages-action/pull/1799) | #1798 Keep obsolete XML Resolver releases off the renderer classpath | **merged** |
| [#1798](https://github.com/zerocracy/pages-action/issues/1798) | An incremental Saxon build can load a different XML Resolver version from the one in the Makefile | closed |
| [#1797](https://github.com/zerocracy/pages-action/pull/1797) | #1796 Read the release tag only after a successful complete response | **merged** |
| [#1796](https://github.com/zerocracy/pages-action/issues/1796) | A failed release transfer can still produce an update banner | closed |
| [#1795](https://github.com/zerocracy/pages-action/pull/1795) | #1794 Validate the factbase and badge XML documents in make verify | **merged** |
| [#1794](https://github.com/zerocracy/pages-action/issues/1794) | The Docker verification accepts truncated XML and a badge outside the SVG namespace | closed |
| [#1793](https://github.com/zerocracy/pages-action/pull/1793) | #1792 Resolve a relative judges wrapper before changing workspaces | **merged** |
| [#1792](https://github.com/zerocracy/pages-action/issues/1792) | A relative JUDGES wrapper with arguments stops working after the version check | closed |
| [#1791](https://github.com/zerocracy/pages-action/pull/1791) | #1790 Drop removed stylesheets when rebuilding local report assets | **merged** |
| [#1790](https://github.com/zerocracy/pages-action/issues/1790) | Incremental builds keep removed XSL includes available to Saxon | closed |
| [#1789](https://github.com/zerocracy/pages-action/pull/1789) | #1788 Preserve integer amounts until the EVA summary computes the ratios | **merged** |
| [#1788](https://github.com/zerocracy/pages-action/issues/1788) | The EVA summary reports missing data for integer amounts with valid performance indices | closed |
| [#1787](https://github.com/zerocracy/pages-action/pull/1787) | #1786 Sum integer awards exactly before computing balances and averages | open |
| [#1786](https://github.com/zerocracy/pages-action/issues/1786) | Offsetting integer awards lose a point in the running balance, Pay and badge | open |
| [#1785](https://github.com/zerocracy/pages-action/pull/1785) | #1784 Use integral day counts from floating-point policies in the awards duration | **merged** |
| [#1784](https://github.com/zerocracy/pages-action/issues/1784) | A policy exported as 7.0 days prevents the awards report from opening | closed |
| [#1783](https://github.com/zerocracy/pages-action/pull/1783) | #1782 Match each declared policy area when choosing the awards window | **merged** |
| [#1782](https://github.com/zerocracy/pages-action/issues/1782) | An HR policy shared with another area is skipped when calculating the running balance | closed |
| [#1781](https://github.com/zerocracy/pages-action/pull/1781) | #1780 Read a single human flag when counting awards and balances | open |
| [#1780](https://github.com/zerocracy/pages-action/issues/1780) | A repeated is_human flag stops Vitals from rendering an award | open |
| [#1779](https://github.com/zerocracy/pages-action/pull/1779) | #1778 Break weekly terrain measurement ties by numeric fact ID | **merged** |
| [#1778](https://github.com/zerocracy/pages-action/issues/1778) | The DoT table picks different weekly values from the same tied measurements in a different XML order | closed |
| [#1777](https://github.com/zerocracy/pages-action/pull/1777) | #1776 Identify incomplete repository records without linking to the GitHub home page | **merged** |
| [#1776](https://github.com/zerocracy/pages-action/issues/1776) | Repository details without a name create empty links to the GitHub home page | closed |
| [#1775](https://github.com/zerocracy/pages-action/pull/1775) | #1774 Keep the latest nonblank terrain measurement for each week | **merged** |
| [#1774](https://github.com/zerocracy/pages-action/issues/1774) | A later blank terrain measurement hides a recorded value for the same week | closed |
| [#1773](https://github.com/zerocracy/pages-action/pull/1773) | #1772 Skip invalid repository IDs before looking up report metadata | **merged** |
| [#1772](https://github.com/zerocracy/pages-action/issues/1772) | An imported repository name stops Vitals from refreshing later repositories | closed |
| [#1771](https://github.com/zerocracy/pages-action/pull/1771) | #1770 Reject empty Maven artifacts when preparing the renderer | **merged** |
| [#1770](https://github.com/zerocracy/pages-action/issues/1770) | Make installs a zero-byte renderer JAR and then treats it as up to date | closed |
| [#1769](https://github.com/zerocracy/pages-action/pull/1769) | #1768 Fail the entry check when no shell tests are found | **merged** |
| [#1768](https://github.com/zerocracy/pages-action/issues/1768) | The entry test runner returns success when discovery finds no shell tests | closed |
| [#1767](https://github.com/zerocracy/pages-action/pull/1767) | #1766 Resolve the input workspace from the invocation directory | **merged** |
| [#1766](https://github.com/zerocracy/pages-action/issues/1766) | A relative GITHUB_WORKSPACE can select a different factbase through CDPATH | closed |
| [#1765](https://github.com/zerocracy/pages-action/pull/1765) | #1764 Verify all six generated files before publishing the report | open |
| [#1764](https://github.com/zerocracy/pages-action/issues/1764) | A successful print command that omits a dump leaves a mixed report in the output directory | open |
| [#1763](https://github.com/zerocracy/pages-action/pull/1763) | #1762 Preserve the last saved bylaws on a failed replacement | **merged** |
| [#1762](https://github.com/zerocracy/pages-action/issues/1762) | A failed write in add-bylaws-html removes the last published policy | closed |
| [#1761](https://github.com/zerocracy/pages-action/pull/1761) | #1760 Stop refreshing repository names when GitHub rate-limits the scan | **merged** |
| [#1760](https://github.com/zerocracy/pages-action/issues/1760) | Repository name refresh keeps making requests after GitHub rate-limits the scan | closed |
| [#1757](https://github.com/zerocracy/pages-action/pull/1757) | #1754 Keep complete repository metadata when a refresh write fails | **merged** |
| [#1756](https://github.com/zerocracy/pages-action/pull/1756) | #1751 Distinguish the report generation time from its data cutoff | open |
| [#1755](https://github.com/zerocracy/pages-action/pull/1755) | #1750 Keep the latest assessment stable across unrelated note edits | open |
| [#1754](https://github.com/zerocracy/pages-action/issues/1754) | A failed metadata write removes the previous repository from the stored report data | closed |
| [#1753](https://github.com/zerocracy/pages-action/pull/1753) | #1746 Preserve comparable baselines across Vitals metric source changes | open |
| [#1752](https://github.com/zerocracy/pages-action/pull/1752) | #1748 Keep tied metric baselines stable across unrelated edits | **merged** |
| [#1751](https://github.com/zerocracy/pages-action/issues/1751) | Vitals reports the data cutoff as the time the page was generated | open |
| [#1750](https://github.com/zerocracy/pages-action/issues/1750) | Editing an unrelated note changes the assessment shown in Vitals | open |
| [#1749](https://github.com/zerocracy/pages-action/pull/1749) | #1747 Open Vitals chart controls on a visible series | **merged** |
| [#1748](https://github.com/zerocracy/pages-action/issues/1748) | An unrelated edit changes QoD growth when the earliest observations share a timestamp | closed |
| [#1747](https://github.com/zerocracy/pages-action/issues/1747) | Opening the QoS chart table shows a hidden series instead of the only plotted line | closed |
| [#1746](https://github.com/zerocracy/pages-action/issues/1746) | A QoS metric loses its baseline when a later week switches between a recorded average and raw samples | open |
| [#1745](https://github.com/zerocracy/pages-action/pull/1745) | #1743 Match the EVA summary to the chart when observations are tied | **merged** |
| [#1744](https://github.com/zerocracy/pages-action/pull/1744) | #1742 Identify normalized changes in QoS and QoD chart values | **merged** |
| [#1743](https://github.com/zerocracy/pages-action/issues/1743) | The EVA summary and chart report different indices for observations tied at the latest timestamp | closed |
| [#1742](https://github.com/zerocracy/pages-action/issues/1742) | Vitals presents normalized QoS and QoD changes as raw metric values | closed |
| [#1741](https://github.com/zerocracy/pages-action/pull/1741) | #1740 Preserve observed values in Vitals chart tooltips | **merged** |
| [#1740](https://github.com/zerocracy/pages-action/issues/1740) | Vitals chart tooltips round distinct nonzero changes to zero | closed |
| [#1739](https://github.com/zerocracy/pages-action/pull/1739) | #1738 Warn about large Vitals downloads using each exported file size | open |
| [#1738](https://github.com/zerocracy/pages-action/issues/1738) | Vitals checks the binary Factbase size when warning about large XML and HTML downloads | open |
| [#1737](https://github.com/zerocracy/pages-action/pull/1737) | #1736 Identify local Vitals builds without a release link | **merged** |
| [#1736](https://github.com/zerocracy/pages-action/issues/1736) | The default local Vitals build links its version to a nonexistent release | closed |
| [#1735](https://github.com/zerocracy/pages-action/pull/1735) | #1734 Wrap long project and repository names in Vitals | **merged** |
| [#1734](https://github.com/zerocracy/pages-action/issues/1734) | Long project and repository names widen Vitals beyond a phone viewport | closed |
| [#1733](https://github.com/zerocracy/pages-action/pull/1733) | #1730 Preserve an existing product report when output filenames collide | **merged** |
| [#1732](https://github.com/zerocracy/pages-action/pull/1732) | #1731 Report unavailable Fbe version metadata in Vitals | **merged** |
| [#1731](https://github.com/zerocracy/pages-action/issues/1731) | Vitals displays an empty Fbe version when package metadata is unavailable | closed |
| [#1730](https://github.com/zerocracy/pages-action/issues/1730) | Publishing foo-vitals.fb overwrites the Vitals page generated from foo.fb | closed |
| [#1729](https://github.com/zerocracy/pages-action/pull/1729) | #2 Migrate the Renovate base preset to config:recommended | **merged** |
| [#1728](https://github.com/zerocracy/pages-action/pull/1728) | Distinguish downloadable facts from facts added while generating Vitals | open |
| [#1727](https://github.com/zerocracy/pages-action/pull/1727) | Keep award balances and contributor counts together across GitHub login casing | **merged** |
| [#1726](https://github.com/zerocracy/pages-action/pull/1726) | Resolve historical award logins to one recipient in Vitals | open |
| [#1720](https://github.com/zerocracy/pages-action/pull/1720) | #1719 Keep a custom judges executable path intact across entry dispatch | **merged** |
| [#1719](https://github.com/zerocracy/pages-action/issues/1719) | Running entry fixtures from a checkout with spaces splits the judges executable path | closed |
| [#1718](https://github.com/zerocracy/pages-action/pull/1718) | #1717 Keep the report body visible when its embedded stylesheet is empty | **merged** |
| [#1717](https://github.com/zerocracy/pages-action/issues/1717) | An empty embedded stylesheet produces a blank browser page even though the Vitals transform succeeds | closed |
| [#1716](https://github.com/zerocracy/pages-action/pull/1716) | #1715 Select the most recent finite observation per metric and week | **merged** |
| [#1715](https://github.com/zerocracy/pages-action/issues/1715) | A late non-finite sample removes an earlier usable measurement from the weekly chart | closed |
| [#1714](https://github.com/zerocracy/pages-action/pull/1714) | #1713 Track the Vitals page and SVG badge as outputs of each local fixture | **merged** |
| [#1713](https://github.com/zerocracy/pages-action/issues/1713) | Rebuilding a local HTML fixture succeeds while its removed Vitals or badge output stays missing | closed |
| [#1712](https://github.com/zerocracy/pages-action/pull/1712) | #1711 Expose the plotted weekly measurements in a native HTML table | open |
| [#1711](https://github.com/zerocracy/pages-action/issues/1711) | Weekly QoS, QoD and EVA measurements cannot be read when the chart scripts are unavailable | open |
| [#1710](https://github.com/zerocracy/pages-action/pull/1710) | #1709 Resolve the action directory against the invocation directory independently of CDPATH | **merged** |
| [#1709](https://github.com/zerocracy/pages-action/issues/1709) | An explicit relative action directory is resolved inside the input workspace before judges update | closed |
| [#1708](https://github.com/zerocracy/pages-action/pull/1708) | #1707 Read scalar repository metadata consistently when a fact has multiple values | **merged** |
| [#1707](https://github.com/zerocracy/pages-action/issues/1707) | A repository detail with multiple stored values produces a nonexistent link and inflated counters in Vitals | closed |
| [#1706](https://github.com/zerocracy/pages-action/pull/1706) | #1705 Index award identities by the same scalar account ID as their reconciliations | open |
| [#1705](https://github.com/zerocracy/pages-action/issues/1705) | The awards report can assign a multi-valued contributor ID to someone else and repeatedly scans the identity history | open |
| [#1704](https://github.com/zerocracy/pages-action/pull/1704) | #1703 Make award and payout details readable with JavaScript disabled | open |
| [#1703](https://github.com/zerocracy/pages-action/issues/1703) | A static Vitals page opened with JavaScript disabled hides every award reason, source link and payout | open |
| [#1702](https://github.com/zerocracy/pages-action/pull/1702) | #1701 Keep week headers visible above Dimensions of Terrain measurements on narrow screens | open |
| [#1701](https://github.com/zerocracy/pages-action/issues/1701) | The Dimensions of Terrain table hides the weeks of its measurements on narrow screens | open |
| [#1700](https://github.com/zerocracy/pages-action/pull/1700) | #1699 Announce a successful badge copy in the vitals report | open |
| [#1699](https://github.com/zerocracy/pages-action/issues/1699) | Copying badge Markdown provides no accessible success message | open |
| [#1698](https://github.com/zerocracy/pages-action/pull/1698) | #1697 Look up historical names only when a report recipient needs one | open |
| [#1697](https://github.com/zerocracy/pages-action/issues/1697) | Repeated report enrichment reads and sorts the entire identity history even when every award already has a login | open |
| [#1696](https://github.com/zerocracy/pages-action/pull/1696) | #1695 Forward a job cancellation to the active report renderer | open |
| [#1695](https://github.com/zerocracy/pages-action/issues/1695) | Cancelling report generation during a Saxon transform or HTML minification leaves the renderer working | open |
| [#1694](https://github.com/zerocracy/pages-action/pull/1694) | #1693 Update the README example from the latest published release | **merged** |
| [#1693](https://github.com/zerocracy/pages-action/issues/1693) | The README can recommend a Git tag that has never been published as a stable release | closed |
| [#1692](https://github.com/zerocracy/pages-action/pull/1692) | #1691 Keep repository facts when a refresh returns their existing metadata | open |
| [#1691](https://github.com/zerocracy/pages-action/issues/1691) | Refreshing identical repository metadata replaces its fact and attributes it to a later report job | open |
| [#1690](https://github.com/zerocracy/pages-action/pull/1690) | #1689 Escape Markdown delimiters in the published badge destinations | open |
| [#1689](https://github.com/zerocracy/pages-action/issues/1689) | A literal parenthesis in the report base URL breaks the badge copied into a GitHub README | open |
| [#1688](https://github.com/zerocracy/pages-action/pull/1688) | #1687 Skip the release lookup when an adless report has no update banner | **merged** |
| [#1687](https://github.com/zerocracy/pages-action/issues/1687) | Adless reports query the latest GitHub release even though they never display its result | closed |
| [#1686](https://github.com/zerocracy/pages-action/pull/1686) | #1685 Preserve the proportions of wide project logos in narrow Vitals headers | **merged** |
| [#1685](https://github.com/zerocracy/pages-action/issues/1685) | Wide PNG project logos are squeezed horizontally in narrow Vitals headers | closed |
| [#1684](https://github.com/zerocracy/pages-action/pull/1684) | #1683 Build the Docker smoke-test fixture without installing the renderer on the host | **merged** |
| [#1683](https://github.com/zerocracy/pages-action/issues/1683) | The Docker smoke test fails before creating its fixture when the host cannot download XML Resolver | closed |
| [#1682](https://github.com/zerocracy/pages-action/pull/1682) | #1681 Keep the current assessment summary when its text, date and count match | **merged** |
| [#1681](https://github.com/zerocracy/pages-action/issues/1681) | Rendering identical assessments replaces the assessment summary and records a new job even when its sources are identical | closed |
| [#1680](https://github.com/zerocracy/pages-action/pull/1680) | #1679 Attribute awards and reconciliations to accounts within their source | open |
| [#1679](https://github.com/zerocracy/pages-action/issues/1679) | GitHub and GitLab users with the same numeric account ID share one award row and payable balance | open |
| [#1678](https://github.com/zerocracy/pages-action/pull/1678) | Deduplicate repository IDs as the facts are read | **merged** |
| [#1677](https://github.com/zerocracy/pages-action/pull/1677) | Calculate award dates only for facts that contain an award | open |
| [#1676](https://github.com/zerocracy/pages-action/pull/1676) | Group terrain observations by week before calculating table cells | **merged** |
| [#1675](https://github.com/zerocracy/pages-action/pull/1675) | Share the chronological week order across chart axes and series | **merged** |
| [#1674](https://github.com/zerocracy/pages-action/pull/1674) | Stream the exact log from a failed entry test | **merged** |
| [#1673](https://github.com/zerocracy/pages-action/pull/1673) | Find each metric’s normalization baseline during the chronological pass | **merged** |
| [#1672](https://github.com/zerocracy/pages-action/pull/1672) | Read just the report metadata when preparing the Actions summary | **merged** |
| [#1671](https://github.com/zerocracy/pages-action/pull/1671) | #1670 Anchor the local ESLint installation to the pages-action checkout | **merged** |
| [#1670](https://github.com/zerocracy/pages-action/issues/1670) | make install puts the local ESLint dependency into an unrelated parent npm project | closed |
| [#1669](https://github.com/zerocracy/pages-action/pull/1669) | Preserve selected report text across relative-time refreshes | **merged** |
| [#1668](https://github.com/zerocracy/pages-action/pull/1668) | #1667 Show the weekly values of the selected Vitals chart line | **merged** |
| [#1667](https://github.com/zerocracy/pages-action/issues/1667) | Keyboard users can select Vitals chart lines but cannot read their weekly values | closed |
| [#1666](https://github.com/zerocracy/pages-action/pull/1666) | #1665 Install HTML Tidy directly when the Linux build already runs as root | **merged** |
| [#1665](https://github.com/zerocracy/pages-action/issues/1665) | make install cannot install HTML Tidy in a root Debian environment without sudo | closed |
| [#1664](https://github.com/zerocracy/pages-action/pull/1664) | Give the standalone award badge one accessible name and score | open |
| [#1663](https://github.com/zerocracy/pages-action/pull/1663) | Show the points and source for awards before the first visible week | closed unmerged |
| [#1662](https://github.com/zerocracy/pages-action/pull/1662) | Make links and status text distinguishable in the vitals report | open |
| [#1661](https://github.com/zerocracy/pages-action/pull/1661) | Expose the report header, main content and footer to landmark navigation | **merged** |
| [#1660](https://github.com/zerocracy/pages-action/pull/1660) | Identify the measurement for each row of the weekly terrain report | open |
| [#1659](https://github.com/zerocracy/pages-action/pull/1659) | Honor reduced motion when displaying and updating report charts | **merged** |
| [#1658](https://github.com/zerocracy/pages-action/pull/1658) | Resolve custom social preview images against the published report directory | open |
| [#1657](https://github.com/zerocracy/pages-action/pull/1657) | Make the badge copy control work with Space and describe its action | **merged** |
| [#1656](https://github.com/zerocracy/pages-action/pull/1656) | #1655 Exclude retired identity records when resolving award logins | open |
| [#1655](https://github.com/zerocracy/pages-action/issues/1655) | Retired identity observations override active contributor logins in the awards report | open |
| [#1654](https://github.com/zerocracy/pages-action/pull/1654) | #1653 Render local and Docker fixtures from private working copies | open |
| [#1653](https://github.com/zerocracy/pages-action/issues/1653) | Running the Docker fixture changes the data exported by the next local fixture build | open |
| [#1652](https://github.com/zerocracy/pages-action/pull/1652) | #1651 Validate the value used to normalize each scalar metric | **merged** |
| [#1651](https://github.com/zerocracy/pages-action/issues/1651) | An unused non-finite value drops an otherwise valid scalar QoS metric from the chart | closed |
| [#1650](https://github.com/zerocracy/pages-action/pull/1650) | #1649 Rebuild a missing Docker image before running the build fixture | **merged** |
| [#1649](https://github.com/zerocracy/pages-action/issues/1649) | make entry cannot recover after the locally built Docker image is pruned | closed |
| [#1648](https://github.com/zerocracy/pages-action/pull/1648) | #1647 Validate the generated SVG without enabling HTTP connections | **merged** |
| [#1647](https://github.com/zerocracy/pages-action/issues/1647) | The standalone SVG badge validation raises NameError before reading a valid local SVG | closed |
| [#1646](https://github.com/zerocracy/pages-action/pull/1646) | #1645 Stop Vitals publication if a required browser asset cannot be read | **merged** |
| [#1645](https://github.com/zerocracy/pages-action/issues/1645) | An unreadable stylesheet or JavaScript bundle is published as an empty inline asset | closed |
| [#1644](https://github.com/zerocracy/pages-action/pull/1644) | #1643 Use one nonblank login from multi-valued identity names | **merged** |
| [#1643](https://github.com/zerocracy/pages-action/issues/1643) | An identity with multiple name values yields a missing award login or a profile URL combining several handles | closed |
| [#1642](https://github.com/zerocracy/pages-action/pull/1642) | #1641 Keep the existing bylaws fact when the policy HTML is unchanged | **merged** |
| [#1641](https://github.com/zerocracy/pages-action/issues/1641) | Publishing unchanged bylaws records a deletion and insertion on every run | closed |
| [#1640](https://github.com/zerocracy/pages-action/pull/1640) | #1639 Handle service-unavailable responses from the online HTML validator | open |
| [#1639](https://github.com/zerocracy/pages-action/issues/1639) | The optional online HTML check fails the entire make job when the W3C service returns HTTP 503 | open |
| [#1638](https://github.com/zerocracy/pages-action/pull/1638) | #1637 Rebuild the Vitals JavaScript bundle after a source file is removed | **merged** |
| [#1637](https://github.com/zerocracy/pages-action/issues/1637) | Removing a browser script leaves its old code in target/js/main.js after make assets | closed |
| [#1636](https://github.com/zerocracy/pages-action/pull/1636) | #1635 Include the extension-only factbase in automatic discovery | **merged** |
| [#1635](https://github.com/zerocracy/pages-action/issues/1635) | Auto-detection misses a factbase named .fb and silently selects a different file if both exist | closed |
| [#1634](https://github.com/zerocracy/pages-action/pull/1634) | #1633 Check only artifacts produced by the current Docker fixture run | **merged** |
| [#1633](https://github.com/zerocracy/pages-action/issues/1633) | make verify accepts a badge left by an earlier Docker run when the current run omits it | closed |
| [#1632](https://github.com/zerocracy/pages-action/pull/1632) | #1631 Keep entry scripts from consuming the discovery stream | **merged** |
| [#1631](https://github.com/zerocracy/pages-action/issues/1631) | An entry that reads standard input consumes later test paths and leaves make entries green | closed |
| [#1621](https://github.com/zerocracy/pages-action/pull/1621) | #1613 Include the average reward in the Vitals badge text alternative | **merged** |
| [#1620](https://github.com/zerocracy/pages-action/pull/1620) | #1612 Expose the open and closed state of award details | **merged** |
| [#1619](https://github.com/zerocracy/pages-action/pull/1619) | #1611 Normalize the configured day count before building the awards window | open |
| [#1618](https://github.com/zerocracy/pages-action/pull/1618) | #1610 Sort weekly payout entries by their recorded instants | **merged** |
| [#1617](https://github.com/zerocracy/pages-action/pull/1617) | #1608 Check the denominator used by each earned-value index | **merged** |
| [#1616](https://github.com/zerocracy/pages-action/pull/1616) | #1607 Check for a source factbase collision before generating reports | **merged** |
| [#1615](https://github.com/zerocracy/pages-action/pull/1615) | #1603 Separate the report from existing Markdown in the step summary | **merged** |
| [#1614](https://github.com/zerocracy/pages-action/pull/1614) | #1601 Use the public Pages URL fallback only for GitHub.com repositories | **merged** |
| [#1613](https://github.com/zerocracy/pages-action/issues/1613) | The Vitals discipline badge hides the average reward from its text alternative | closed |
| [#1612](https://github.com/zerocracy/pages-action/issues/1612) | The award-details link does not expose whether its rows are expanded | closed |
| [#1611](https://github.com/zerocracy/pages-action/issues/1611) | Whitespace in days_of_running_balance prevents the awards window from rendering | open |
| [#1610](https://github.com/zerocracy/pages-action/issues/1610) | Multiple payouts in a weekly cell appear in import order instead of transaction order | closed |
| [#1608](https://github.com/zerocracy/pages-action/issues/1608) | A zero in a later cost or planned-value entry hides a valid earned-value chart index | closed |
| [#1607](https://github.com/zerocracy/pages-action/issues/1607) | Publishing to the source directory can replace the input factbase with its XML dump | closed |
| [#1606](https://github.com/zerocracy/pages-action/pull/1606) | #1598 Identify award recipients by account ID when their login is unavailable | **merged** |
| [#1605](https://github.com/zerocracy/pages-action/pull/1605) | #1597 Select the first nonblank text value of an assessment | **merged** |
| [#1604](https://github.com/zerocracy/pages-action/pull/1604) | #1596 Check the truth value of report fixture XPath assertions | **merged** |
| [#1603](https://github.com/zerocracy/pages-action/issues/1603) | Appending a report to an unterminated summary line can leave its figures inside a code fence | closed |
| [#1602](https://github.com/zerocracy/pages-action/pull/1602) | #1595 Require nonempty generated artifacts in Docker verification | **merged** |
| [#1601](https://github.com/zerocracy/pages-action/issues/1601) | Reports from an enterprise GitHub host advertise an unrelated github.io publication URL | closed |
| [#1600](https://github.com/zerocracy/pages-action/pull/1600) | #1594 Propagate HTML Tidy execution failures while allowing warnings | **merged** |
| [#1599](https://github.com/zerocracy/pages-action/issues/1599) | A removed repository stays in the report because its cached details reference themselves | open |
| [#1598](https://github.com/zerocracy/pages-action/issues/1598) | An award with only a contributor ID links to the GitHub home page | closed |
| [#1597](https://github.com/zerocracy/pages-action/issues/1597) | A blank first text value hides a later nonblank assessment in the same fact | closed |
| [#1596](https://github.com/zerocracy/pages-action/issues/1596) | A false boolean XPath in a report fixture passes make validation | closed |
| [#1595](https://github.com/zerocracy/pages-action/issues/1595) | make verify accepts a zero-byte SVG badge as a complete Docker output | closed |
| [#1594](https://github.com/zerocracy/pages-action/issues/1594) | Make treats an unavailable HTML validator as a successful check | closed |
| [#1587](https://github.com/zerocracy/pages-action/pull/1587) | #1586 Add keyboard controls for chart-line visibility in Vitals | **merged** |
| [#1586](https://github.com/zerocracy/pages-action/issues/1586) | Keyboard users cannot show a hidden series in the Quantity of Deliverables chart | closed |
| [#1585](https://github.com/zerocracy/pages-action/pull/1585) | #1584 Run CSS validation without the renderer JARs | **merged** |
| [#1584](https://github.com/zerocracy/pages-action/issues/1584) | CSS validation stops before compiling stylesheets when XML Resolver is unavailable | closed |
| [#1583](https://github.com/zerocracy/pages-action/pull/1583) | #1581 Keep an unchanged normalized sample when its average is unusable | **merged** |
| [#1582](https://github.com/zerocracy/pages-action/pull/1582) | #1580 Check the source of each repository counter in the vitals report | **merged** |
| [#1581](https://github.com/zerocracy/pages-action/issues/1581) | normalize-metrics rewrites an unchanged raw-sample fact when its average is unusable | closed |
| [#1580](https://github.com/zerocracy/pages-action/issues/1580) | Repository rendering tests accept the open-issue count under the fork label | closed |
| [#1579](https://github.com/zerocracy/pages-action/pull/1579) | #1578: publish reports from read-only factbases | **merged** |
| [#1578](https://github.com/zerocracy/pages-action/issues/1578) | Publishing a read-only factbase fails during enrichment and leaves the output empty | closed |
| [#1572](https://github.com/zerocracy/pages-action/issues/1572) | Changing the Actions summary writer leaves the local Docker image marked up to date | closed |
| [#1568](https://github.com/zerocracy/pages-action/issues/1568) | GitHub repository IDs are looked up without checking the fact's source | open |
| [#1565](https://github.com/zerocracy/pages-action/issues/1565) | Hovering an earlier weekly metric shows the date of a different observation | open |
| [#1564](https://github.com/zerocracy/pages-action/pull/1564) | #1563: Include every repository ID referenced by a fact | **merged** |
| [#1563](https://github.com/zerocracy/pages-action/issues/1563) | The repository list drops all but the first repository referenced by a fact | closed |
| [#1562](https://github.com/zerocracy/pages-action/pull/1562) | #1561: Select the most recent recorded login when identity facts are absent | **merged** |
| [#1561](https://github.com/zerocracy/pages-action/issues/1561) | Out-of-order awards link to a contributor’s old GitHub login | closed |
| [#1559](https://github.com/zerocracy/pages-action/issues/1559) | An incomplete award formula stops Vitals from publishing the other bylaws | open |
| [#1558](https://github.com/zerocracy/pages-action/pull/1558) | #1557: Expand details for the selected contributor identity | **merged** |
| [#1557](https://github.com/zerocracy/pages-action/issues/1557) | Award details from two contributors with the same login expand together | closed |
| [#1556](https://github.com/zerocracy/pages-action/pull/1556) | #1555: Use raw QoS samples when their reported average is unusable | **merged** |
| [#1555](https://github.com/zerocracy/pages-action/issues/1555) | An unusable reported average hides valid raw QoS samples | closed |
| [#1554](https://github.com/zerocracy/pages-action/pull/1554) | #1553: Render indented award policies in bylaws | **merged** |
| [#1553](https://github.com/zerocracy/pages-action/issues/1553) | Valid indented award policies are missing from the generated bylaws | closed |
| [#1552](https://github.com/zerocracy/pages-action/pull/1552) | #1551: Count named contributors without IDs in Vitals descriptions | **merged** |
| [#1551](https://github.com/zerocracy/pages-action/issues/1551) | Vitals descriptions omit named contributors whose award records have no account ID | closed |
| [#1541](https://github.com/zerocracy/pages-action/pull/1541) | #1537 Keep a known login when a later identity has no name | **merged** |
| [#1540](https://github.com/zerocracy/pages-action/pull/1540) | #1536 Count complete UTC months independently of the viewer time zone | **merged** |
| [#1539](https://github.com/zerocracy/pages-action/pull/1539) | #1535 Record the image ID during the build that tags pages-action | **merged** |
| [#1538](https://github.com/zerocracy/pages-action/pull/1538) | #1530 Trim newline whitespace around comma-separated dump columns | **merged** |
| [#1537](https://github.com/zerocracy/pages-action/issues/1537) | A nameless identity record erases a known contributor login in the awards table | closed |
| [#1536](https://github.com/zerocracy/pages-action/issues/1536) | The month-end relative-time example from #969 still miscounts west of UTC | closed |
| [#1535](https://github.com/zerocracy/pages-action/issues/1535) | The Docker recipe builds the image twice just to record the image ID | closed |
| [#1534](https://github.com/zerocracy/pages-action/pull/1534) | #1529 Check publication destinations before replacing the previous report | **merged** |
| [#1533](https://github.com/zerocracy/pages-action/pull/1533) | #1528 Verify all six documented Docker outputs | **merged** |
| [#1532](https://github.com/zerocracy/pages-action/pull/1532) | #1526 Omit unavailable repository figures from the vitals list | **merged** |
| [#1530](https://github.com/zerocracy/pages-action/issues/1530) | A multiline comma-separated columns list passes a newline as part of a property name | closed |
| [#1529](https://github.com/zerocracy/pages-action/issues/1529) | A directory in place of an output file leaves a partially replaced report | closed |
| [#1528](https://github.com/zerocracy/pages-action/issues/1528) | make verify succeeds when the Docker run omits its documented SVG badge | closed |
| [#1527](https://github.com/zerocracy/pages-action/pull/1527) | Handle overflow when computing earned-value ratios | **merged** |
| [#1526](https://github.com/zerocracy/pages-action/issues/1526) | Repositories with partial metadata show empty star, fork and issue counts | closed |
| [#1523](https://github.com/zerocracy/pages-action/pull/1523) | #700 Keep the awards week headers visible on scroll | **merged** |
| [#1522](https://github.com/zerocracy/pages-action/issues/1522) | The QoS chart puts equal instants into different weeks when their offsets differ | open |
| [#1521](https://github.com/zerocracy/pages-action/issues/1521) | Finite earned-value amounts can overflow the CPI or SPI and abort vitals rendering | closed |
| [#1520](https://github.com/zerocracy/pages-action/issues/1520) | A mixed valid and malformed when property aborts the vitals transform | open |
| [#1477](https://github.com/zerocracy/pages-action/pull/1477) | fix(#1178): track pinned npm build tools with Renovate | **merged** |
| [#1476](https://github.com/zerocracy/pages-action/pull/1476) | Append the published vitals figures to the Actions summary | **merged** |
| [#1474](https://github.com/zerocracy/pages-action/pull/1474) | Use the published vitals report as its canonical URL | **merged** |
| [#1473](https://github.com/zerocracy/pages-action/pull/1473) | Use the project logo for adless social previews | **merged** |
| [#1472](https://github.com/zerocracy/pages-action/pull/1472) | Limit contributor-name writes to awards and reconciliations | **merged** |
| [#1471](https://github.com/zerocracy/pages-action/pull/1471) | Test bylaws selection with a non-HR PMP before HR | **merged** |
| [#1462](https://github.com/zerocracy/pages-action/pull/1462) | #1433: invalidate the Docker image when a source is deleted | **merged** |
| [#1361](https://github.com/zerocracy/pages-action/pull/1361) | #1356: round decimal halves away from zero | **merged** |

## yegor256/factbase

| | Title | State |
| --- | --- | --- |
| [#2362](https://github.com/yegor256/factbase/pull/2362) | #2361: Distinguish index work from result ordering in the Rake checks | open |
| [#2361](https://github.com/yegor256/factbase/issues/2361) | Rake counts result ordering as a range index rebuild, then flags the syntax test header | open |
| [#2356](https://github.com/yegor256/factbase/pull/2356) | #2355: Check where empty stops evaluating its inner predicate | open |
| [#2355](https://github.com/yegor256/factbase/issues/2355) | The empty tests still pass when a subquery scans every row after its first match | open |
| [#2354](https://github.com/yegor256/factbase/pull/2354) | #2353: Filter on the last value of an alias and reuse a parameterized projection | open |
| [#2353](https://github.com/yegor256/factbase/issues/2353) | An alias can lose later values without failing the as tests | open |
| [#2352](https://github.com/yegor256/factbase/pull/2352) | #2351: Check both output columns of a join across several matching rows | open |
| [#2351](https://github.com/yegor256/factbase/issues/2351) | The join tests miss a lost second mapping in the README example | open |
| [#2350](https://github.com/yegor256/factbase/pull/2350) | #2349: Exercise negated field comparisons when the index cannot predict equality | open |
| [#2349](https://github.com/yegor256/factbase/issues/2349) | The index tests let an unavailable prediction erase every match of a negated comparison | open |
| [#2348](https://github.com/yegor256/factbase/pull/2348) | #2347: Keep matching scores when only part of a range parameter is comparable | open |
| [#2347](https://github.com/yegor256/factbase/issues/2347) | The range tests let an index drop matches when mixed limits have no common ordering | open |
| [#2346](https://github.com/yegor256/factbase/pull/2346) | #2345: Use the same input batch before and after import callbacks | open |
| [#2345](https://github.com/yegor256/factbase/issues/2345) | Refilling a buffer in an import callback changes which batch reaches the factbase | open |
| [#2344](https://github.com/yegor256/factbase/pull/2344) | #2343: Check order and multiplicity of typed values in XML | open |
| [#2343](https://github.com/yegor256/factbase/issues/2343) | XML tests allow reversing a property or dropping repeated values | open |
| [#2342](https://github.com/yegor256/factbase/pull/2342) | #2341: Keep chained and deferred delete_if calls on the tape | open |
| [#2341](https://github.com/yegor256/factbase/issues/2341) | Chaining delete_if on a tape silently drops the second deletion from its log | open |
| [#2340](https://github.com/yegor256/factbase/pull/2340) | #2339: Validate the slow operation threshold before the first write | open |
| [#2339](https://github.com/yegor256/factbase/issues/2339) | A bad time_tolerate can make a failed Logged insert leave a new row | open |
| [#2338](https://github.com/yegor256/factbase/pull/2338) | #2337: Test range and lazy results from a custom query term | open |
| [#2337](https://github.com/yegor256/factbase/issues/2337) | No query test notices when an enumerable returned by defn loses its later values | open |
| [#2336](https://github.com/yegor256/factbase/pull/2336) | #2335: Check that Tallied can call append before allowing changes | open |
| [#2335](https://github.com/yegor256/factbase/issues/2335) | Tallied can delete a row before reporting a missing churn recorder | open |
| [#2334](https://github.com/yegor256/factbase/pull/2334) | #2333: Check missing Rules dependencies and the validator used on writes | open |
| [#2333](https://github.com/yegor256/factbase/issues/2333) | Removing all three nil checks from Rules leaves the suite green | open |
| [#2332](https://github.com/yegor256/factbase/pull/2332) | #2331: Keep map insertions on the tape when chaining appends | open |
| [#2331](https://github.com/yegor256/factbase/issues/2331) | Chaining two map insertions puts the second map into the list of inserted IDs | open |
| [#2330](https://github.com/yegor256/factbase/pull/2330) | #2329: Verify numeric zero through selection, deletion and computed expressions | open |
| [#2329](https://github.com/yegor256/factbase/issues/2329) | The zero tests allow a string containing 0 to select a row for deletion | open |
| [#2328](https://github.com/yegor256/factbase/pull/2328) | #2327: Check the stored and exported values of a mixed JSON history | open |
| [#2327](https://github.com/yegor256/factbase/issues/2327) | The JSON tests pass when exporting a list permanently replaces its timestamps with strings | open |
| [#2326](https://github.com/yegor256/factbase/pull/2326) | #2325: Exercise multivalued sorters with prefixes, ties and mixed components | open |
| [#2325](https://github.com/yegor256/factbase/issues/2325) | Flatten tests miss later components of a multivalued sorter | open |
| [#2324](https://github.com/yegor256/factbase/pull/2324) | #2323: Name the query receiver when a logged deletion returns an invalid count | open |
| [#2323](https://github.com/yegor256/factbase/issues/2323) | Logged names the wrong class when delete! returns an invalid count | open |
| [#2322](https://github.com/yegor256/factbase/pull/2322) | #2321: Check the accepted and rejected arguments of CachedFactbase | open |
| [#2321](https://github.com/yegor256/factbase/issues/2321) | CachedFactbase tests let either constructor check disappear | open |
| [#2320](https://github.com/yegor256/factbase/pull/2320) | #2319: Compute all three churn totals before updating the counters | open |
| [#2319](https://github.com/yegor256/factbase/issues/2319) | Churn counts part of a rejected append again on retry | open |
| [#2318](https://github.com/yegor256/factbase/pull/2318) | #2317: Check deferred reads and chained writes through TapedArray#each | open |
| [#2317](https://github.com/yegor256/factbase/issues/2317) | TapedArray tests miss two ways to bypass change tracking through each | open |
| [#2316](https://github.com/yegor256/factbase/pull/2316) | #2315: Read transaction property lists when rendering a single fact as YAML | open |
| [#2315](https://github.com/yegor256/factbase/issues/2315) | Single-fact YAML loses the values of a fact built from a transaction map | open |
| [#2314](https://github.com/yegor256/factbase/pull/2314) | #2313: Separate the array returned by a synchronized import from live storage | open |
| [#2313](https://github.com/yegor256/factbase/issues/2313) | Clearing the return value of SyncFactbase#import removes the stored facts | open |
| [#2312](https://github.com/yegor256/factbase/pull/2312) | #2311: Check transaction map reads when iteration is deferred | open |
| [#2311](https://github.com/yegor256/factbase/issues/2311) | The transaction map tests miss a write through a deferred read | open |
| [#2310](https://github.com/yegor256/factbase/pull/2310) | #2309: Materialize transaction property lists on direct assignment and store | open |
| [#2309](https://github.com/yegor256/factbase/issues/2309) | Assigning one property list to another in a transaction stores the transaction wrapper | open |
| [#2308](https://github.com/yegor256/factbase/pull/2308) | #2307: Detach duplicated transaction rows and property lists from the journal | open |
| [#2307](https://github.com/yegor256/factbase/issues/2307) | Editing a duplicate of a transaction row or its property can change the original | open |
| [#2306](https://github.com/yegor256/factbase/pull/2306) | #2305: Read the installed rows when a deferred transaction query runs after exit | open |
| [#2305](https://github.com/yegor256/factbase/issues/2305) | A deferred query counts the same insertion twice after a transaction commits | open |
| [#2304](https://github.com/yegor256/factbase/pull/2304) | #2303: Fall back to range evaluation for unsupported bound lists | open |
| [#2303](https://github.com/yegor256/factbase/issues/2303) | An indexed range with no hits can hide an unsupported parameter value | open |
| [#2302](https://github.com/yegor256/factbase/pull/2302) | #2301: Include the query owner in shared row and scalar cache keys | open |
| [#2301](https://github.com/yegor256/factbase/issues/2301) | A shared hash can return rows from a different CachedFactbase | open |
| [#2300](https://github.com/yegor256/factbase/pull/2300) | #2299: Keep the transaction property handle when chaining an append | open |
| [#2299](https://github.com/yegor256/factbase/issues/2299) | Retaining the result of a property append can lose the next write after rollback | open |
| [#2298](https://github.com/yegor256/factbase/pull/2298) | #2297: Return a copy of the logged query text | open |
| [#2297](https://github.com/yegor256/factbase/issues/2297) | Editing a Logged query label can make the next cached query return the wrong row | open |
| [#2295](https://github.com/yegor256/factbase/pull/2295) | #2294 Compare text consistently in min and max without rewriting imported values | open |
| [#2294](https://github.com/yegor256/factbase/issues/2294) | Importing the same city names as UTF-16LE swaps min and max | open |
| [#2293](https://github.com/yegor256/factbase/pull/2293) | #2292 Keep retained property handles with their own array on deletion or replacement | open |
| [#2292](https://github.com/yegor256/factbase/issues/2292) | An old property handle writes into a replacement array inside a transaction | open |
| [#2291](https://github.com/yegor256/factbase/pull/2291) | #2290 Check surviving facts before committing a direct Rules deletion | open |
| [#2290](https://github.com/yegor256/factbase/issues/2290) | Direct deletes through Rules can leave a child without its parent | open |
| [#2289](https://github.com/yegor256/factbase/pull/2289) | #2288 Look up environment names supplied as wide query parameters | open |
| [#2288](https://github.com/yegor256/factbase/issues/2288) | Looking up an environment setting fails when its name comes from a UTF-16 parameter | open |
| [#2287](https://github.com/yegor256/factbase/pull/2287) | #2286 Keep matches anchors on the whole value across text encodings | open |
| [#2286](https://github.com/yegor256/factbase/issues/2286) | A UTF-16 pattern with whole-value anchors accepts a single matching line | open |
| [#2281](https://github.com/yegor256/factbase/pull/2281) | #2280 Preserve XML labels that have no Unicode mapping in their declared encoding | open |
| [#2280](https://github.com/yegor256/factbase/issues/2280) | XML export silently turns unmappable Windows-1252 bytes into a different label | open |
| [#2279](https://github.com/yegor256/factbase/pull/2279) | #2278 Count edits made through transaction maps in Tallied | open |
| [#2278](https://github.com/yegor256/factbase/issues/2278) | A transaction can commit an edit through each while Tallied reports no changes | open |
| [#2277](https://github.com/yegor256/factbase/pull/2277) | #2276 Preserve individual values when reading and appending fact properties | open |
| [#2276](https://github.com/yegor256/factbase/issues/2276) | Appending values to a row read from JSON can lose a number and concatenate two names | open |
| [#2275](https://github.com/yegor256/factbase/pull/2275) | #2274 Check symbol keys on modified transaction maps before commit | open |
| [#2274](https://github.com/yegor256/factbase/issues/2274) | A committed sum changes after a binary round trip when a transaction writes symbol keys | open |
| [#2273](https://github.com/yegor256/factbase/pull/2273) | #2272 Compare transaction rows and property lists by value without recording writes | open |
| [#2272](https://github.com/yegor256/factbase/issues/2272) | Comparing a transaction row with the same hash gives false and can register a write | open |
| [#2271](https://github.com/yegor256/factbase/pull/2271) | #2270 Keep edits to an env fallback separate from the query input | open |
| [#2270](https://github.com/yegor256/factbase/issues/2270) | Appending to an env fallback changes the path used by later queries | open |
| [#2269](https://github.com/yegor256/factbase/pull/2269) | #2268 Identify the fact behind a failed JSON character conversion | open |
| [#2268](https://github.com/yegor256/factbase/issues/2268) | JSON export loses the fact and property names for an unmappable Windows-1252 byte | open |
| [#2267](https://github.com/yegor256/factbase/pull/2267) | #2266 Allow property readers to handle a symbol before the full dispatcher is loaded | open |
| [#2266](https://github.com/yegor256/factbase/issues/2266) | Exists raises an uninitialized constant error on a property name in a fresh process | open |
| [#2265](https://github.com/yegor256/factbase/pull/2265) | #2264 Invalidate an index when a shared plain fact handle appends a value | open |
| [#2264](https://github.com/yegor256/factbase/issues/2264) | A warmed equality index misses values appended through the original plain factbase | open |
| [#2263](https://github.com/yegor256/factbase/pull/2263) | #2262 Normalize symbol keys on explicit query subsets | open |
| [#2262](https://github.com/yegor256/factbase/issues/2262) | Restricting a sum to the original input maps drops rows with symbol keys | open |
| [#2261](https://github.com/yegor256/factbase/pull/2261) | #2260 Read individual index values as a single entry when a column also contains lists | open |
| [#2260](https://github.com/yegor256/factbase/issues/2260) | An index drops a single integer from a one-value query and raises on equality | open |
| [#2259](https://github.com/yegor256/factbase/pull/2259) | #2258 Preserve a timeout raised by an inner decorator in Impatient queries | open |
| [#2258](https://github.com/yegor256/factbase/issues/2258) | Impatient reports its full deadline when a nested logger times out immediately | open |
| [#2257](https://github.com/yegor256/factbase/pull/2257) | #2256 Apply transaction deletions by occurrence when a source map repeats | open |
| [#2256](https://github.com/yegor256/factbase/issues/2256) | A transactional unique delete removes a repeated row that survives the same plain delete | open |
| [#2255](https://github.com/yegor256/factbase/pull/2255) | #2254 Preserve scalar values and sort timestamps chronologically when flattening maps | open |
| [#2254](https://github.com/yegor256/factbase/issues/2254) | A scalar false, float or timestamp stops JSON, YAML and XML export | open |
| [#2253](https://github.com/yegor256/factbase/pull/2253) | #2252 Check transaction map edits against Inv before commit | open |
| [#2252](https://github.com/yegor256/factbase/issues/2252) | Editing units through a transaction map lets a negative value pass an Inv check | open |
| [#2251](https://github.com/yegor256/factbase/pull/2251) | #2250 Keep unmappable bytes alongside readable text in YAML exports | open |
| [#2250](https://github.com/yegor256/factbase/issues/2250) | A Windows-1252 byte without a Unicode mapping stops the entire YAML export | open |
| [#2249](https://github.com/yegor256/factbase/pull/2249) | #2248 Report the first failed condition without evaluating the rule again | open |
| [#2248](https://github.com/yegor256/factbase/issues/2248) | Reporting a failed rule can run a skipped assertion or blame a property that passed | open |
| [#2247](https://github.com/yegor256/factbase/pull/2247) | #2246 Report partial reads when a caller stops a logged query early | open |
| [#2246](https://github.com/yegor256/factbase/issues/2246) | Logged records no query when the caller takes the first match | open |
| [#2245](https://github.com/yegor256/factbase/pull/2245) | #2244 Check operator tokens before building the query tree | closed unmerged |
| [#2244](https://github.com/yegor256/factbase/issues/2244) | Printing a query with a quoted operator turns a failing expression into a matching one | closed |
| [#2243](https://github.com/yegor256/factbase/pull/2243) | #2242 Refresh cached and indexed lookups after a transaction map changes | open |
| [#2242](https://github.com/yegor256/factbase/issues/2242) | A transaction misses a newly added tag when the map came from each | open |
| [#2241](https://github.com/yegor256/factbase/pull/2241) | #2240 Preserve invalid equality filter errors when an index predicts no rows | open |
| [#2240](https://github.com/yegor256/factbase/issues/2240) | An indexed lookup silently accepts a malformed list of issue numbers when no key matches | open |
| [#2239](https://github.com/yegor256/factbase/pull/2239) | #2238 Preserve repeated concrete assignments when simplifying query trees | open |
| [#2238](https://github.com/yegor256/factbase/issues/2238) | Simplifying a query built with concrete As operands loses one projected value | open |
| [#2237](https://github.com/yegor256/factbase/pull/2237) | #2236 Clear fresh fact IDs even if a scalar indexed query raises | open |
| [#2236](https://github.com/yegor256/factbase/issues/2236) | A failed scalar allocation leaves a later write invisible to an indexed lookup | open |
| [#2235](https://github.com/yegor256/factbase/pull/2235) | #2234 Detach mutable scalar answers from query and term caches | open |
| [#2234](https://github.com/yegor256/factbase/issues/2234) | Editing a label returned by one query changes the outcome of a different cached predicate | open |
| [#2232](https://github.com/yegor256/factbase/pull/2232) | #2231 Decode text parameters before combining them in concat and sprintf | open |
| [#2231](https://github.com/yegor256/factbase/issues/2231) | Building a label with concat or sprintf fails for text from different encodings | open |
| [#2230](https://github.com/yegor256/factbase/pull/2230) | #2229 Keep projections computed by transaction rules out of stored facts | open |
| [#2229](https://github.com/yegor256/factbase/issues/2229) | Transaction validation stores a rule’s temporary total on every fact | open |
| [#2228](https://github.com/yegor256/factbase/pull/2228) | #2227 Reset nested unique filters when reusing a query built with concrete operators | open |
| [#2227](https://github.com/yegor256/factbase/issues/2227) | A reused query skips every row on its second run when a concrete operator wraps unique | open |
| [#2226](https://github.com/yegor256/factbase/pull/2226) | #2225 Build missing index entries independently of the supplied Hash default | open |
| [#2225](https://github.com/yegor256/factbase/issues/2225) | A default value in the supplied index makes the first equality lookup fail | open |
| [#2224](https://github.com/yegor256/factbase/pull/2224) | #2223 Print wide strings in traces while preserving the original query result | open |
| [#2223](https://github.com/yegor256/factbase/issues/2223) | Tracing a UTF-16LE query parameter raises instead of returning its value | open |
| [#2222](https://github.com/yegor256/factbase/pull/2222) | #2221 Deduplicate normalized values before building compound equality keys | open |
| [#2221](https://github.com/yegor256/factbase/issues/2221) | The compound equality index keeps hundreds of references to one fact for two distinct keys | open |
| [#2220](https://github.com/yegor256/factbase/pull/2220) | #2219 Check writes against stored properties when a query adds aliases | open |
| [#2219](https://github.com/yegor256/factbase/issues/2219) | A query alias counts as a stored property when Rules checks a write | open |
| [#2213](https://github.com/yegor256/factbase/pull/2213) | #2212 Run concrete selectors through the query lifecycle in join, empty and agg | open |
| [#2212](https://github.com/yegor256/factbase/issues/2212) | Join accepts a concrete selector but the inner query still rejects it | open |
| [#2211](https://github.com/yegor256/factbase/pull/2211) | #2210 Validate scalar query results with the same types as term operands | open |
| [#2210](https://github.com/yegor256/factbase/issues/2210) | An at expression accepts a String subclass inside eq but fails when read through Query#one | open |
| [#2209](https://github.com/yegor256/factbase/pull/2209) | #2208 Accept boolean operands in when the same way as in other logical terms | open |
| [#2208](https://github.com/yegor256/factbase/issues/2208) | When rejects a boolean property even though its equivalent disjunction accepts it | open |
| [#2207](https://github.com/yegor256/factbase/pull/2207) | #2206 Treat an individual timestamp as one value in aggregate scans | open |
| [#2206](https://github.com/yegor256/factbase/issues/2206) | Min and max try to iterate a Time when the input mixes scalar values and lists | open |
| [#2205](https://github.com/yegor256/factbase/pull/2205) | #2204 Decode wide query parameters before parsing numbers, timestamps and durations | open |
| [#2204](https://github.com/yegor256/factbase/issues/2204) | Numeric and time conversions reject valid UTF-16 parameters before parsing the text | open |
| [#2203](https://github.com/yegor256/factbase/pull/2203) | #2202 Resolve aggregate parameters when the selector reads them | open |
| [#2202](https://github.com/yegor256/factbase/issues/2202) | An aggregate enumerates unused parameters even when the selector has no variables | open |
| [#2201](https://github.com/yegor256/factbase/pull/2201) | #2200 Load arithmetic operators independently of the full query parser | open |
| [#2200](https://github.com/yegor256/factbase/issues/2200) | Using Div directly requires an unrelated arithmetic operator to have loaded first | open |
| [#2199](https://github.com/yegor256/factbase/pull/2199) | #2198 Detect duplicate query bindings when normalizing parameter names | open |
| [#2198](https://github.com/yegor256/factbase/issues/2198) | Two equal parameter hashes can select different facts depending on key order | open |
| [#2197](https://github.com/yegor256/factbase/pull/2197) | #2196 Remember parameter values at the time prev and unique see them | open |
| [#2196](https://github.com/yegor256/factbase/issues/2196) | Editing a string between rows changes what prev remembers and which tuples unique has seen | open |
| [#2195](https://github.com/yegor256/factbase/pull/2195) | #2194 Delete the selected position when a backing array repeats a fact | open |
| [#2194](https://github.com/yegor256/factbase/issues/2194) | Deleting the last fact removes the first when both positions reuse one map | open |
| [#2193](https://github.com/yegor256/factbase/pull/2193) | #2192 Detach selections returned by either and at from parameter arrays | open |
| [#2192](https://github.com/yegor256/factbase/issues/2192) | Removing an item from an either result also removes it from later query inputs | open |
| [#2191](https://github.com/yegor256/factbase/pull/2191) | #2190 Check for a stored selection before reading a caller-supplied cache | open |
| [#2190](https://github.com/yegor256/factbase/issues/2190) | A Hash default can turn the first query on a populated cached factbase into an empty result | open |
| [#2189](https://github.com/yegor256/factbase/pull/2189) | #2188 Report scope changes while a logged query yields its facts | open |
| [#2188](https://github.com/yegor256/factbase/issues/2188) | Logged reports finding one fact out of zero if the consumer removes the last match | open |
| [#2187](https://github.com/yegor256/factbase/pull/2187) | #2186 Discard rolled-back assignments on retained query results | open |
| [#2186](https://github.com/yegor256/factbase/issues/2186) | A fact kept from a rolled-back transaction reports a value it no longer contains | open |
| [#2185](https://github.com/yegor256/factbase/pull/2185) | #2184 Sort exported text by its characters across source encodings | open |
| [#2184](https://github.com/yegor256/factbase/issues/2184) | Exporting the same names from UTF-16LE instead of UTF-8 changes their order | open |
| [#2183](https://github.com/yegor256/factbase/pull/2183) | #2182 Resolve lazy equality parameters before merging index hits | open |
| [#2182](https://github.com/yegor256/factbase/issues/2182) | An equality query with a lazy filter as a parameter fails only on the indexed factbase | open |
| [#2181](https://github.com/yegor256/factbase/pull/2181) | #2180 Reevaluate queries that call user-defined predicates | open |
| [#2180](https://github.com/yegor256/factbase/issues/2180) | A cached selection keeps matching the previous definition of a predicate | open |
| [#2179](https://github.com/yegor256/factbase/pull/2179) | #2178 Validate postprocessor operands when evaluation skips prediction | open |
| [#2178](https://github.com/yegor256/factbase/issues/2178) | Negative head limits and malformed sort expressions quietly return true through Query#one | open |
| [#2177](https://github.com/yegor256/factbase/pull/2177) | #2176 Reject projected property names that shadow public result methods | open |
| [#2176](https://github.com/yegor256/factbase/issues/2176) | An alias named class gives different answers through dot and bracket access | open |
| [#2175](https://github.com/yegor256/factbase/pull/2175) | #2174 Normalize identity hashes before looking up property names | open |
| [#2174](https://github.com/yegor256/factbase/issues/2174) | Properties from an identity hash appear in each but disappear from queries | open |
| [#2173](https://github.com/yegor256/factbase/pull/2173) | #2172 Keep term declarations and removals in execution order during simplification | open |
| [#2172](https://github.com/yegor256/factbase/issues/2172) | Repeating a definition after undef in one expression leaves the term undefined | open |
| [#2171](https://github.com/yegor256/factbase/pull/2171) | #2170 Isolate editable strings in transactional snapshots | open |
| [#2170](https://github.com/yegor256/factbase/issues/2170) | Rolling back an in-place change to imported text leaves the original fact changed | open |
| [#2169](https://github.com/yegor256/factbase/pull/2169) | #2168 Preserve search history when an aggregate evaluates unique or prev | open |
| [#2168](https://github.com/yegor256/factbase/issues/2168) | CachedFactbase changes which rows pass an aggregate containing unique or prev | open |
| [#2167](https://github.com/yegor256/factbase/pull/2167) | #2166 Recheck existing facts against a nonempty import in Rules | open |
| [#2166](https://github.com/yegor256/factbase/issues/2166) | An import can break a limit on an existing fact even when every incoming row passes its rule | open |
| [#2165](https://github.com/yegor256/factbase/pull/2165) | #2164 Return a separate array for projected properties in query results | open |
| [#2164](https://github.com/yegor256/factbase/issues/2164) | Changing an array returned by a projected row alters subsequent cached queries | open |
| [#2163](https://github.com/yegor256/factbase/pull/2163) | #2162 Preserve group names in regexp backreferences and subexpression calls | open |
| [#2162](https://github.com/yegor256/factbase/issues/2162) | Referencing a named group can disable the final whole-value anchor in matches | open |
| [#2161](https://github.com/yegor256/factbase/pull/2161) | #2160 Decode valid UTF-8 byte strings in single-fact YAML | open |
| [#2160](https://github.com/yegor256/factbase/issues/2160) | Single-fact YAML prints UTF-8 bytes as unrelated characters after a binary import | open |
| [#2159](https://github.com/yegor256/factbase/pull/2159) | #2158 Reject text stuck to the opening quote of a multiline literal | open |
| [#2158](https://github.com/yegor256/factbase/issues/2158) | A multiline string glued to a property can become a nonexistent property name | open |
| [#2157](https://github.com/yegor256/factbase/pull/2157) | #2156 Merge equality index hits by input position | open |
| [#2156](https://github.com/yegor256/factbase/issues/2156) | Combining equality buckets loses one occurrence of a repeated fact and changes the result order | open |
| [#2155](https://github.com/yegor256/factbase/pull/2155) | #2154 Keep empty query parameter lists distinct from missing values | open |
| [#2154](https://github.com/yegor256/factbase/issues/2154) | An empty department filter inside agg unexpectedly selects the department of each outer fact | open |
| [#2152](https://github.com/yegor256/factbase/pull/2152) | #2151 Detach converted strings and times from the original query parameters | **merged** |
| [#2151](https://github.com/yegor256/factbase/issues/2151) | Changing the result of a conversion can modify the original query parameters | closed |
| [#2150](https://github.com/yegor256/factbase/pull/2150) | #2149 Recheck duplicate predicates after an intervening write | open |
| [#2149](https://github.com/yegor256/factbase/issues/2149) | Simplification drops a repeated predicate even when an intervening assignment changes its result | open |
| [#2148](https://github.com/yegor256/factbase/pull/2148) | #2147 Validate transaction maps changed through `Rules#each` | open |
| [#2147](https://github.com/yegor256/factbase/issues/2147) | `Rules#txn` commits a second value for a single-valued property edited through `each` | open |
| [#2146](https://github.com/yegor256/factbase/pull/2146) | #2145 Preserve terminating subnanosecond fractions in ISO 8601 exports | **merged** |
| [#2145](https://github.com/yegor256/factbase/issues/2145) | JSON, XML and single-fact YAML print two distinct subnanosecond times as one instant | closed |
| [#2144](https://github.com/yegor256/factbase/pull/2144) | #2143 Delay rounding large integer operands in mixed arithmetic | **merged** |
| [#2143](https://github.com/yegor256/factbase/issues/2143) | Subtracting a Float from a larger integer can turn a positive balance into zero | closed |
| [#2142](https://github.com/yegor256/factbase/pull/2142) | #2141 Treat missing keys as absent when normalizing maps with defaults | **merged** |
| [#2141](https://github.com/yegor256/factbase/issues/2141) | A Hash default makes a write to one property match unrelated missing properties | closed |
| [#2140](https://github.com/yegor256/factbase/pull/2140) | #2139 Give imported rows and property arrays independent storage | open |
| [#2139](https://github.com/yegor256/factbase/issues/2139) | Imported rows can disappear together when a transaction deletes only one | open |
| [#2138](https://github.com/yegor256/factbase/pull/2138) | #2137 Recheck dependent facts after inserts in transactions with a UID | **merged** |
| [#2137](https://github.com/yegor256/factbase/issues/2137) | A transaction with `uid` can insert a fact that breaks a rule on an existing row | closed |
| [#2136](https://github.com/yegor256/factbase/pull/2136) | #2135 Validate each incoming fact's UID before importing a batch | **merged** |
| [#2135](https://github.com/yegor256/factbase/issues/2135) | `Rules#import` accepts two values for the configured UID on one fact | closed |
| [#2134](https://github.com/yegor256/factbase/pull/2134) | #2133 Render wide query parameters as UTF-8 in `Logged` | **merged** |
| [#2133](https://github.com/yegor256/factbase/issues/2133) | Logging a scalar UTF-16 parameter raises after a successful query | closed |
| [#2132](https://github.com/yegor256/factbase/pull/2132) | #2131 Snapshot strings assigned through query results | **merged** |
| [#2131](https://github.com/yegor256/factbase/issues/2131) | Editing an assigned string changes the getter on a query result but leaves the stored value intact | closed |
| [#2130](https://github.com/yegor256/factbase/pull/2130) | #2129 Defer unsupported equality parameters to ordinary evaluation | **merged** |
| [#2129](https://github.com/yegor256/factbase/issues/2129) | An equality index miss hides an invalid query parameter | closed |
| [#2128](https://github.com/yegor256/factbase/pull/2128) | #2127 Keep static terms fresh when a caller edits a query subset | **merged** |
| [#2127](https://github.com/yegor256/factbase/issues/2127) | `CachedFactbase` keeps a stale count after the supplied query subset changes | closed |
| [#2126](https://github.com/yegor256/factbase/pull/2126) | #2125 Deduplicate range matches by input position | **merged** |
| [#2125](https://github.com/yegor256/factbase/issues/2125) | Range indexes omit a matching row when a map occupies two input positions | closed |
| [#2124](https://github.com/yegor256/factbase/pull/2124) | #2123 Report decimal underflow in `to_float` | **merged** |
| [#2123](https://github.com/yegor256/factbase/issues/2123) | `to_float` silently matches a nonzero decimal string as zero | closed |
| [#2122](https://github.com/yegor256/factbase/pull/2122) | #2121 Preserve finite fractions when `div` receives very large integers | **merged** |
| [#2121](https://github.com/yegor256/factbase/issues/2121) | `div` returns NaN for a finite fraction of two large integers | closed |
| [#2120](https://github.com/yegor256/factbase/pull/2120) | #2119 Keep operand-count errors visible when an index predicts no matches | **merged** |
| [#2119](https://github.com/yegor256/factbase/issues/2119) | Indexed queries can hide an extra operand by predicting an empty result | closed |
| [#2118](https://github.com/yegor256/factbase/pull/2118) | #2117 Reject overflowing offset minutes in strings converted by `to_time` | **merged** |
| [#2117](https://github.com/yegor256/factbase/issues/2117) | `to_time` interprets a string ending in `+01:60` as an instant at `+02:00` | closed |
| [#2116](https://github.com/yegor256/factbase/pull/2116) | #2115 Detach mutable `min` and `max` results from imported facts | **merged** |
| [#2115](https://github.com/yegor256/factbase/issues/2115) | Editing a string returned by `min` or `max` rewrites an imported fact | closed |
| [#2111](https://github.com/yegor256/factbase/pull/2111) | Reject overflowing offset minutes in query timestamps | open |
| [#2110](https://github.com/yegor256/factbase/pull/2110) | Preserve malformed source-encoded bytes in XML exports | open |
| [#2105](https://github.com/yegor256/factbase/pull/2105) | #2104: Move the SPDX header up and give the failed-copy double `copied?` | closed unmerged |
| [#2104](https://github.com/yegor256/factbase/issues/2104) | `rake` fails on master: RuboCop rejects an SPDX header and a test double lacks `copied?` | closed |
| [#2100](https://github.com/yegor256/factbase/pull/2100) | #2099: Resolve symbol property names in export sorters | **merged** |
| [#2099](https://github.com/yegor256/factbase/issues/2099) | Exporting with a symbol sorter silently leaves facts in insertion order | closed |
| [#2098](https://github.com/yegor256/factbase/pull/2098) | #2097: Preserve small contributions when summing floating point values | **merged** |
| [#2097](https://github.com/yegor256/factbase/issues/2097) | sum loses a representable residual when large positive and negative amounts cancel | closed |
| [#2095](https://github.com/yegor256/factbase/issues/2095) | The documented ToYAML safe_load call raises on two facts sharing a Time | open |
| [#2094](https://github.com/yegor256/factbase/pull/2094) | #2093: Preserve valid UTF-8 bytes when encoding facts as JSON | **merged** |
| [#2093](https://github.com/yegor256/factbase/issues/2093) | ToJSON raises JSON::GeneratorError for binary strings containing valid UTF-8 text | closed |
| [#2092](https://github.com/yegor256/factbase/pull/2092) | #2091: Evaluate scalar literals in size and type queries | **merged** |
| [#2091](https://github.com/yegor256/factbase/issues/2091) | size and type reject literal values that work when supplied through parameters | closed |
| [#2090](https://github.com/yegor256/factbase/pull/2090) | #2089: Print an empty YAML mapping for an empty fact | **merged** |
| [#2089](https://github.com/yegor256/factbase/issues/2089) | FactAsYaml turns an empty fact into YAML null | closed |
| [#2088](https://github.com/yegor256/factbase/pull/2088) | #1494: Count plain tallied imports without decoding the batch twice | **merged** |
| [#2085](https://github.com/yegor256/factbase/pull/2085) | #1410: Invalidate scoped indexes when a fact is replaced at the same position | **merged** |
| [#2084](https://github.com/yegor256/factbase/pull/2084) | #1323: Migrate the coverage configuration without changing measured files | **merged** |
| [#2083](https://github.com/yegor256/factbase/pull/2083) | #1063: Reject an hour that silently advances a time literal to the next day | **merged** |
| [#2080](https://github.com/yegor256/factbase/pull/2080) | #1222: Reuse comparability and merge new values into warm range indexes | **merged** |
| [#2079](https://github.com/yegor256/factbase/pull/2079) | #1306: Log the number of facts added by successful imports | **merged** |
| [#2078](https://github.com/yegor256/factbase/pull/2078) | #1392: Delegate plain array imports without decoding the same stream twice | **merged** |
| [#2077](https://github.com/yegor256/factbase/pull/2077) | #1140: Document inclusive comparisons, time conversion and diagnostics | **merged** |
| [#2076](https://github.com/yegor256/factbase/pull/2076) | #1153: Verify an exhausted iteration budget before the next fetch | **merged** |
| [#2075](https://github.com/yegor256/factbase/pull/2075) | #1343: Cover a warm index after a property-only transaction | **merged** |
| [#2074](https://github.com/yegor256/factbase/pull/2074) | #1357: Protect head deletion when two facts have equal contents | **merged** |
| [#2073](https://github.com/yegor256/factbase/pull/2073) | #1150: Check commit-time validation of identified facts | **merged** |
| [#2072](https://github.com/yegor256/factbase/pull/2072) | #1344: Verify that indexed conjunctions yield a repeated property value once | **merged** |
| [#2071](https://github.com/yegor256/factbase/pull/2071) | #1397: Cover positional queries after updating existing facts in a transaction | **merged** |
| [#2070](https://github.com/yegor256/factbase/pull/2070) | #1299: Exercise rollback after an insertion in a logged transaction | **merged** |
| [#2044](https://github.com/yegor256/factbase/pull/2044) | #1356: show effective fact values in rule failure diagnostics | **merged** |
| [#2042](https://github.com/yegor256/factbase/pull/2042) | Check parser diagnostics for empty and non-term queries | **merged** |
| [#2041](https://github.com/yegor256/factbase/pull/2041) | Test cache invalidation after inserting an empty fact | **merged** |
| [#2040](https://github.com/yegor256/factbase/pull/2040) | Keep transaction decorators covered through their public entry points | **merged** |
| [#2039](https://github.com/yegor256/factbase/pull/2039) | Test computed operands in inclusive range indexes | **merged** |
| [#2038](https://github.com/yegor256/factbase/pull/2038) | Exercise the closing anchor after a negated Unicode property | **merged** |
| [#2033](https://github.com/yegor256/factbase/pull/2033) | Document repeated property values and append semantics | **merged** |
| [#2029](https://github.com/yegor256/factbase/pull/2029) | Show query parameters in single-result logs | **merged** |
| [#1969](https://github.com/yegor256/factbase/pull/1969) | #1947: skip incompatible encodings while comparing remaining values | **merged** |
| [#1968](https://github.com/yegor256/factbase/pull/1968) | #1943: detach query text from the memoized cache identity | **merged** |
| [#1967](https://github.com/yegor256/factbase/pull/1967) | Publish benchmark results only from the canonical repository | **merged** |
| [#1966](https://github.com/yegor256/factbase/issues/1966) | Benchmark workflow tries to publish maintenance pull requests from contributor forks | closed |
| [#1965](https://github.com/yegor256/factbase/pull/1965) | #894: document how to read YAML timestamps safely | **merged** |

## zerocracy/fbe

| | Title | State |
| --- | --- | --- |
| [#2397](https://github.com/zerocracy/fbe/pull/2397) | #2396 Reuse the first quota lookup when printing an API trace | open |
| [#2396](https://github.com/zerocracy/fbe/issues/2396) | The trace report now checks quota twice and discards its first result | open |
| [#2392](https://github.com/zerocracy/fbe/pull/2392) | #2391 Share creation instants between simulated searches and direct lookups | open |
| [#2391](https://github.com/zerocracy/fbe/issues/2391) | The offline issue lookup starts a creation search one month after its own result | open |
| [#2390](https://github.com/zerocracy/fbe/pull/2390) | #2389 Retain false in sorted iteration over a computed flag | open |
| [#2389](https://github.com/zerocracy/fbe/issues/2389) | Iterating a boolean projection visits true but silently skips every false result | open |
| [#2388](https://github.com/zerocracy/fbe/pull/2388) | #2387 Decide which participants to follow from each evaluated row | open |
| [#2387](https://github.com/zerocracy/fbe/issues/2387) | A short-circuited projection drops a participant on an unrelated conclusion row | open |
| [#2386](https://github.com/zerocracy/fbe/pull/2386) | #2385 Include nested field errors in strict GraphQL queries | open |
| [#2385](https://github.com/zerocracy/fbe/issues/2385) | Graph#query silently returns partial data on an error below the repository field | open |
| [#2384](https://github.com/zerocracy/fbe/pull/2384) | #2383 Keep successful REST responses usable when a quota counter is malformed | open |
| [#2383](https://github.com/zerocracy/fbe/issues/2383) | An unusable quota header turns a successful user lookup into an ArgumentError | open |
| [#2382](https://github.com/zerocracy/fbe/pull/2382) | #2381 Apply exclusions and deduplication to resolved repository names | open |
| [#2381](https://github.com/zerocracy/fbe/issues/2381) | Redirected repository names can bypass exclusions and schedule the same repository twice | open |
| [#2380](https://github.com/zerocracy/fbe/pull/2380) | #2379 Skip a locked SQLite cache even after its connection has opened | open |
| [#2379](https://github.com/zerocracy/fbe/issues/2379) | A lock acquired after SqliteStore opens can abort the request using it | open |
| [#2378](https://github.com/zerocracy/fbe/pull/2378) | #2377 Compare numeric types before skipping a property replacement | open |
| [#2377](https://github.com/zerocracy/fbe/issues/2377) | A numeric overwrite can leave Factbase type queries matching the old value | open |
| [#2367](https://github.com/zerocracy/fbe/pull/2367) | #2366 Retry an HTTP 408 on a REST read within the existing GET budget | open |
| [#2366](https://github.com/zerocracy/fbe/issues/2366) | An HTTP request timeout stops a REST lookup before the next attempt | open |
| [#2365](https://github.com/zerocracy/fbe/pull/2365) | #2364 Validate both fact builders before inserting the first property | open |
| [#2364](https://github.com/zerocracy/fbe/issues/2364) | A rejected property leaves a partial fact that can block a valid retry | open |
| [#2363](https://github.com/zerocracy/fbe/pull/2363) | #2362 Support the current account lookup used by the GitHub events judge | open |
| [#2362](https://github.com/zerocracy/fbe/issues/2362) | The offline client raises on the no-argument user lookup in github-events | open |
| [#2361](https://github.com/zerocracy/fbe/pull/2361) | #2360 Return the existing closed issue fixtures when listing by state | open |
| [#2360](https://github.com/zerocracy/fbe/issues/2360) | Offline issue listings return only open issues even when a judge asks for closed ones | open |
| [#2359](https://github.com/zerocracy/fbe/pull/2359) | #2358 Find simulated check runs by the ID returned for their repository | open |
| [#2358](https://github.com/zerocracy/fbe/issues/2358) | All seven checks disappear when the offline client looks up a ref by repository ID | open |
| [#2357](https://github.com/zerocracy/fbe/pull/2357) | #2356 Expand each resolved review thread once across GraphQL pages | open |
| [#2356](https://github.com/zerocracy/fbe/issues/2356) | An overlapping GraphQL review thread is returned twice and its extra comments are fetched twice | open |
| [#2355](https://github.com/zerocracy/fbe/pull/2355) | #2354 Preserve subsecond ordering when the SQLite cache evicts old responses | open |
| [#2354](https://github.com/zerocracy/fbe/issues/2354) | A recently read response can be evicted before older entries accessed in the same second | open |
| [#2353](https://github.com/zerocracy/fbe/pull/2353) | #2352 Keep string comparisons literal in published award formulas | open |
| [#2352](https://github.com/zerocracy/fbe/issues/2352) | An award condition can be billed correctly but turn into a missing placeholder in the bylaw | open |
| [#2351](https://github.com/zerocracy/fbe/pull/2351) | #2350 Prevent late GitHub responses from restoring spent quota | open |
| [#2350](https://github.com/zerocracy/fbe/issues/2350) | Two concurrent API responses arriving out of order can undo a zero quota reading | open |
| [#2349](https://github.com/zerocracy/fbe/pull/2349) | #2348 Page issue and commit searches in the offline GitHub client | open |
| [#2348](https://github.com/zerocracy/fbe/issues/2348) | Manual GitHub searches repeat the first results on every page in testing mode | open |
| [#2347](https://github.com/zerocracy/fbe/pull/2347) | #2346 Filter offline pull requests by head owner, branch and target | open |
| [#2346](https://github.com/zerocracy/fbe/issues/2346) | An offline pull request lookup returns unrelated source and target branches | open |
| [#2345](https://github.com/zerocracy/fbe/pull/2345) | #2344 List the requested user’s offline repositories | open |
| [#2344](https://github.com/zerocracy/fbe/issues/2344) | Looking up another user’s repositories offline still returns yegor256 projects | open |
| [#2343](https://github.com/zerocracy/fbe/pull/2343) | #2342 Resolve numeric repository names in the offline event stream | open |
| [#2342](https://github.com/zerocracy/fbe/issues/2342) | The offline event stream puts a numeric repository ID into the name and URL | open |
| [#2341](https://github.com/zerocracy/fbe/pull/2341) | #2340 Create a fresh SQLite cache with its current columns and indexes | open |
| [#2340](https://github.com/zerocracy/fbe/issues/2340) | Opening a new SQLite cache rebuilds the empty table twice | open |
| [#2339](https://github.com/zerocracy/fbe/pull/2339) | #2338 Validate the optional job ID before entering a valve | open |
| [#2338](https://github.com/zerocracy/fbe/issues/2338) | Invalid valve job IDs escape as different exceptions or run the block in testing mode | open |
| [#2337](https://github.com/zerocracy/fbe/pull/2337) | #2336 Provide both branches on the offline pull request numbered 29 | open |
| [#2336](https://github.com/zerocracy/fbe/issues/2336) | The offline pull request numbered 29 loses its head branch and base repository | open |
| [#2335](https://github.com/zerocracy/fbe/pull/2335) | #2334 Scale SQLite eviction batches to the excess page count | open |
| [#2334](https://github.com/zerocracy/fbe/issues/2334) | The SQLite cache discards all 12 responses when only one page needs to be freed | open |
| [#2333](https://github.com/zerocracy/fbe/pull/2333) | #2332 Validate the iteration and over blocks before scanning repositories | open |
| [#2332](https://github.com/zerocracy/fbe/issues/2332) | An iterator without an over block can pass silently until data arrives | open |
| [#2331](https://github.com/zerocracy/fbe/pull/2331) | #2330 Count published releases by GraphQL node ID across pages | open |
| [#2330](https://github.com/zerocracy/fbe/issues/2330) | Overlapping GraphQL pages inflate the published release count | open |
| [#2329](https://github.com/zerocracy/fbe/pull/2329) | #2328 Report missing conclusion blocks before querying facts | open |
| [#2328](https://github.com/zerocracy/fbe/issues/2328) | A missing conclusion callback can pass silently until a fact matches | open |
| [#2327](https://github.com/zerocracy/fbe/pull/2327) | #2326 List each issue once across overlapping tombstone ranges | open |
| [#2326](https://github.com/zerocracy/fbe/issues/2326) | Overlapping ranges make Tombstone list the same issue repeatedly | open |
| [#2325](https://github.com/zerocracy/fbe/pull/2325) | #2324 Show where a conditional operand ends in award formulas | open |
| [#2324](https://github.com/zerocracy/fbe/issues/2324) | The bylaw hides whether a bonus applies to both branches of an if | open |
| [#2323](https://github.com/zerocracy/fbe/pull/2323) | #2322 Reject the issue range property as a tombstone identifier | open |
| [#2322](https://github.com/zerocracy/fbe/issues/2322) | Setting the tombstone identifier to issues leaves an unreadable record | open |
| [#2321](https://github.com/zerocracy/fbe/pull/2321) | #2320 Check numeric types when matching candidate facts | open |
| [#2320](https://github.com/zerocracy/fbe/issues/2320) | An integer can satisfy a request for a floating-point property in just_one | open |
| [#2319](https://github.com/zerocracy/fbe/pull/2319) | #2318 Keep an absent creation job absent when replacing facts | open |
| [#2318](https://github.com/zerocracy/fbe/issues/2318) | Editing an older fact can wrongly attribute its creation to the current job | open |
| [#2317](https://github.com/zerocracy/fbe/pull/2317) | #2316 Update the iterator marker that supplied the current label | open |
| [#2316](https://github.com/zerocracy/fbe/issues/2316) | Iteration can save progress on a different marker from the one it read | open |
| [#2315](https://github.com/zerocracy/fbe/pull/2315) | #2314 Isolate followed values before handing a derived fact to draw | open |
| [#2314](https://github.com/zerocracy/fbe/issues/2314) | A draw block can change the source fact through a followed property | open |
| [#2313](https://github.com/zerocracy/fbe/pull/2313) | #2312 Validate the job ID before caching a factbase or inserting its first row | open |
| [#2312](https://github.com/zerocracy/fbe/issues/2312) | An invalid job ID leaves an incomplete fact after insert raises | open |
| [#2311](https://github.com/zerocracy/fbe/pull/2311) | #2310 Reject an incomplete commit scan when its history disappears | open |
| [#2310](https://github.com/zerocracy/fbe/issues/2310) | Losing the default branch between history pages produces zero commits with positive changes | open |
| [#2309](https://github.com/zerocracy/fbe/pull/2309) | #2308 Reject unusable names returned by GitHub ID lookups | open |
| [#2308](https://github.com/zerocracy/fbe/issues/2308) | A successful lookup without a usable GitHub name escapes the FBE error handler | open |
| [#2307](https://github.com/zerocracy/fbe/pull/2307) | #2306 Preserve the first occurrence of each review comment across pages | open |
| [#2306](https://github.com/zerocracy/fbe/issues/2306) | An overlapping review thread page returns the same comment twice | open |
| [#2305](https://github.com/zerocracy/fbe/pull/2305) | #2304 Share the query retry budget with HTTP 408 responses | open |
| [#2304](https://github.com/zerocracy/fbe/issues/2304) | A GraphQL read stops on an HTTP 408 even when another attempt would succeed | open |
| [#2303](https://github.com/zerocracy/fbe/pull/2303) | #2302 Require forward progress when paging review threads and comments | open |
| [#2302](https://github.com/zerocracy/fbe/issues/2302) | A stalled review cursor can repeat the same conversation query indefinitely | open |
| [#2301](https://github.com/zerocracy/fbe/pull/2301) | #2300 Count changes once per commit across history pages | open |
| [#2300](https://github.com/zerocracy/fbe/issues/2300) | Overlapping commit history pages inflate the reported lines of change | open |
| [#2299](https://github.com/zerocracy/fbe/pull/2299) | #2298 Ignore null entries when reading commit and release metrics | open |
| [#2298](https://github.com/zerocracy/fbe/issues/2298) | A null commit or release in a GitHub page aborts the entire metric | open |
| [#2297](https://github.com/zerocracy/fbe/pull/2297) | #2296 Resolve the repository once for each simulated issue timeline | open |
| [#2296](https://github.com/zerocracy/fbe/issues/2296) | Issue timeline events from different repositories all point to yegor256/judges | open |
| [#2295](https://github.com/zerocracy/fbe/pull/2295) | #2294 Match author and committer logins in offline commit searches | open |
| [#2294](https://github.com/zerocracy/fbe/issues/2294) | An offline search for commits by one author returns commits from two other accounts | open |
| [#2293](https://github.com/zerocracy/fbe/pull/2293) | #2292 Keep the location and identity of simulated commit comments | open |
| [#2292](https://github.com/zerocracy/fbe/issues/2292) | Whole-commit comments in the fake client appear on line 1 of something.txt | open |
| [#2291](https://github.com/zerocracy/fbe/pull/2291) | #2290 Apply the requested start time to simulated commit history | open |
| [#2290](https://github.com/zerocracy/fbe/issues/2290) | The offline commits_since method returns both commits for a future window | open |
| [#2289](https://github.com/zerocracy/fbe/pull/2289) | #2288 Remember the current user's organization changes in the offline client | open |
| [#2288](https://github.com/zerocracy/fbe/issues/2288) | Removing a membership in the offline client leaves the organization in the next listing | open |
| [#2287](https://github.com/zerocracy/fbe/pull/2287) | #2286 Report the latest matching collection in the statistics skip message | open |
| [#2286](https://github.com/zerocracy/fbe/issues/2286) | The statistics skip message can report an earlier run instead of the last collection | open |
| [#2285](https://github.com/zerocracy/fbe/pull/2285) | #2284 Use projected values for sorted iteration and its progress marker | open |
| [#2284](https://github.com/zerocracy/fbe/issues/2284) | Sorted iteration records the stored value instead of the cursor projected with as | open |
| [#2283](https://github.com/zerocracy/fbe/pull/2283) | #2282 Duplicate mutable values when copying from one fact to another | open |
| [#2282](https://github.com/zerocracy/fbe/issues/2282) | Editing a copied text or timestamp can change the source fact | open |
| [#2281](https://github.com/zerocracy/fbe/pull/2281) | #2280 Skip null entries in GitHub review results | open |
| [#2280](https://github.com/zerocracy/fbe/issues/2280) | A null review entry can break a batch or mark an unreviewed pull as reviewed | open |
| [#2279](https://github.com/zerocracy/fbe/pull/2279) | #2278 Copy each followed property once without trimming its observations | open |
| [#2278](https://github.com/zerocracy/fbe/issues/2278) | Repeating a name in follow duplicates every observation in the derived fact | open |
| [#2277](https://github.com/zerocracy/fbe/pull/2277) | #2276 Reject iterator labels incompatible with integer progress markers | open |
| [#2276](https://github.com/zerocracy/fbe/issues/2276) | An iterator can run its block before discovering that the marker cannot store its cursor | open |
| [#2275](https://github.com/zerocracy/fbe/pull/2275) | #2274 Count closure as the last update of two offline issue records | open |
| [#2274](https://github.com/zerocracy/fbe/issues/2274) | The offline client puts the last update of an issue and a pull request before closure | open |
| [#2273](https://github.com/zerocracy/fbe/pull/2273) | #2272 Use the requested base repository in offline pull request listings | open |
| [#2272](https://github.com/zerocracy/fbe/issues/2272) | The offline pull request list points to a different base repository than the detail view | open |
| [#2271](https://github.com/zerocracy/fbe/pull/2271) | #2270 Read the simulated label change from the issue event list | open |
| [#2270](https://github.com/zerocracy/fbe/issues/2270) | Offline issue events and the timeline credit different people for the same label | open |
| [#2269](https://github.com/zerocracy/fbe/pull/2269) | #2268 Filter offline search results by the requested closure interval | open |
| [#2268](https://github.com/zerocracy/fbe/issues/2268) | Offline searches count pull requests closed before the reporting period | open |
| [#2267](https://github.com/zerocracy/fbe/pull/2267) | #2266 Report nonfinite award points before rounding a bill | open |
| [#2266](https://github.com/zerocracy/fbe/issues/2266) | Award bills accept an infinite point value and fail later during rounding | open |
| [#2265](https://github.com/zerocracy/fbe/pull/2265) | #2264 Check for ambiguous identifiers before deleting batches in Fbe.kill_if | open |
| [#2264](https://github.com/zerocracy/fbe/issues/2264) | Fbe.kill_if deletes a fact rejected by its filter when two facts share an ID | open |
| [#2263](https://github.com/zerocracy/fbe/pull/2263) | #2262 Calculate simulated workflow usage from the run times | open |
| [#2262](https://github.com/zerocracy/fbe/issues/2262) | Offline usage reports 53 seconds for a workflow with a 933-second job | open |
| [#2261](https://github.com/zerocracy/fbe/pull/2261) | #2260 Validate each repository tuple before counting commits in a batch | closed unmerged |
| [#2260](https://github.com/zerocracy/fbe/issues/2260) | A batched commit count accepts a missing branch and sends an empty Git ref | closed |
| [#2259](https://github.com/zerocracy/fbe/pull/2259) | #2258 Use the requested repository in offline commit search results | open |
| [#2258](https://github.com/zerocracy/fbe/issues/2258) | An offline commit search scoped to FBE attributes all three commits to judges-action | open |
| [#2257](https://github.com/zerocracy/fbe/pull/2257) | #2256 Give offline comment reactions stable IDs per comment | open |
| [#2256](https://github.com/zerocracy/fbe/issues/2256) | Four reactions on different simulated comments collapse into a single reaction ID | open |
| [#2255](https://github.com/zerocracy/fbe/pull/2255) | #2254 Keep offline issue type changes consistent across REST and GraphQL | open |
| [#2254](https://github.com/zerocracy/fbe/issues/2254) | The same issue type change has different dates in the offline timeline and GraphQL | open |
| [#2252](https://github.com/zerocracy/fbe/pull/2252) | #2251 Return the simulated quota for either supported rate_limit path | open |
| [#2251](https://github.com/zerocracy/fbe/issues/2251) | The offline client loses the quota when a judge uses the relative rate_limit path | open |
| [#2250](https://github.com/zerocracy/fbe/pull/2250) | #2249 List jobs of simulated workflow run attempts | open |
| [#2249](https://github.com/zerocracy/fbe/issues/2249) | Offline workflow runs cannot provide job timing after the usage endpoint is retired | open |
| [#2248](https://github.com/zerocracy/fbe/pull/2248) | #2247 Respect creation windows in offline issue searches | open |
| [#2247](https://github.com/zerocracy/fbe/issues/2247) | Offline creation-range searches count issues before they exist in the QoS backlog | open |
| [#2246](https://github.com/zerocracy/fbe/pull/2246) | #2245 Follow manual commit pages in the offline GitHub client | open |
| [#2245](https://github.com/zerocracy/fbe/issues/2245) | Manual commit pages repeat every commit and omit the last-page link used by github-events | open |
| [#2244](https://github.com/zerocracy/fbe/pull/2244) | #2243 Keep posted issue comments in the offline GitHub client | open |
| [#2243](https://github.com/zerocracy/fbe/issues/2243) | Issue comments posted by the offline GitHub client disappear from the issue | open |
| [#2242](https://github.com/zerocracy/fbe/issues/2242) | The offline GitHub client returns open milestones when a judge requests closed ones | closed |
| [#2241](https://github.com/zerocracy/fbe/pull/2241) | #2236 Validate in-place property additions before writing to a fact | open |
| [#2240](https://github.com/zerocracy/fbe/pull/2240) | #2239 Isolate open SQLite stores across cache versions | open |
| [#2239](https://github.com/zerocracy/fbe/issues/2239) | An open SQLite cache can read, replace and delete entries from a different version | open |
| [#2238](https://github.com/zerocracy/fbe/pull/2238) | #2237 Load packaged bylaws and Factbase rules from literal installation paths | open |
| [#2237](https://github.com/zerocracy/fbe/issues/2237) | FBE cannot load its packaged bylaws and fact rules from an installation path containing brackets | open |
| [#2236](https://github.com/zerocracy/fbe/issues/2236) | Rejected in-place overwrites leave values behind and prevent a corrected retry | open |
| [#2235](https://github.com/zerocracy/fbe/pull/2235) | #2234 Resolve child directory SHAs in the offline Git tree | open |
| [#2234](https://github.com/zerocracy/fbe/issues/2234) | Following a directory SHA in the offline Git tree returns the root again | open |
| [#2233](https://github.com/zerocracy/fbe/pull/2233) | #2232 Preserve intervening fact edits when an earlier reference is reused | open |
| [#2232](https://github.com/zerocracy/fbe/issues/2232) | Reusing a fact reference for a second edit can undo a change to another property | open |
| [#2231](https://github.com/zerocracy/fbe/pull/2231) | #2 Migrate the Renovate preset and manager names | open |
| [#2230](https://github.com/zerocracy/fbe/pull/2230) | Look up simulated pull requests by their associated commit SHA | open |
| [#2229](https://github.com/zerocracy/fbe/pull/2229) | Report merged pull requests as closed in simulated GitHub searches | open |
| [#2228](https://github.com/zerocracy/fbe/pull/2228) | Page repository releases and contributors in the offline GitHub client | open |
| [#2227](https://github.com/zerocracy/fbe/pull/2227) | Remove accepted repository invitations from the offline client | open |
| [#2226](https://github.com/zerocracy/fbe/pull/2226) | Return an identical comparison when an offline judge compares the same revision | open |
| [#2225](https://github.com/zerocracy/fbe/pull/2225) | Respect author-day comparisons in offline commit searches | open |
| [#2224](https://github.com/zerocracy/fbe/pull/2224) | Filter offline organization memberships by the requested state | open |
| [#2223](https://github.com/zerocracy/fbe/pull/2223) | Restore the Rake build by aligning the quota trace rescue clause | open |
| [#2215](https://github.com/zerocracy/fbe/pull/2215) | #2214 Expose Octokit link relations on offline fake resources | open |
| [#2214](https://github.com/zerocracy/fbe/issues/2214) | Fake GitHub resources lose the link relations Octokit exposes for the same URL fields | open |
| [#2213](https://github.com/zerocracy/fbe/pull/2213) | #2212 Stop expired judges before contacting the GitHub quota endpoint | open |
| [#2212](https://github.com/zerocracy/fbe/issues/2212) | A judge past its lifetime or timeout still starts an HTTP quota check | open |
| [#2211](https://github.com/zerocracy/fbe/pull/2211) | #2210 Share one schema initialization between concurrent Graph queries | open |
| [#2210](https://github.com/zerocracy/fbe/issues/2210) | Concurrent first queries on a shared Graph client each fetch the full GitHub schema | open |
| [#2209](https://github.com/zerocracy/fbe/pull/2209) | #2208 Preserve SQLite cache files that cannot be opened for writing | open |
| [#2208](https://github.com/zerocracy/fbe/issues/2208) | Opening a read-only cache in a writable directory replaces the original database | open |
| [#2207](https://github.com/zerocracy/fbe/pull/2207) | #2206 Use SQLite’s existing unique indexes for cache keys | open |
| [#2206](https://github.com/zerocracy/fbe/issues/2206) | Duplicate SQLite key indexes cause unnecessary eviction of cached API responses | open |
| [#2205](https://github.com/zerocracy/fbe/pull/2205) | #2204 Place simulated reviews on their pull request timeline | open |
| [#2204](https://github.com/zerocracy/fbe/issues/2204) | Fake pull reviews are submitted before their pull request exists | open |
| [#2203](https://github.com/zerocracy/fbe/pull/2203) | #2202 Stage the FBE lockfile with its release version | open |
| [#2202](https://github.com/zerocracy/fbe/issues/2202) | FBE ships a Gemfile.lock that still identifies the tagged gem as 0.0.0 | open |
| [#2201](https://github.com/zerocracy/fbe/pull/2201) | #2200 Cache only GET requests to the quota endpoint | open |
| [#2200](https://github.com/zerocracy/fbe/issues/2200) | The rate-limit cache answers HEAD and POST requests with an earlier GET response | open |
| [#2199](https://github.com/zerocracy/fbe/pull/2199) | #2198 Report the simulated pull merge at its repository event time | open |
| [#2198](https://github.com/zerocracy/fbe/issues/2198) | The simulated merged pull has no closing time or merger and moves its merge date on each lookup | open |
| [#2197](https://github.com/zerocracy/fbe/pull/2197) | #2196 Resolve simulated commit-to-pull links from the fixture SHAs | open |
| [#2196](https://github.com/zerocracy/fbe/issues/2196) | The simulated commit-pulls endpoint links every direct push to an unrelated pull request | open |
| [#2195](https://github.com/zerocracy/fbe/pull/2195) | #2194 Keep the last known age of migrated SQLite cache entries | open |
| [#2194](https://github.com/zerocracy/fbe/issues/2194) | Migrating an older SQLite cache makes expired responses appear newly created | open |
| [#2193](https://github.com/zerocracy/fbe/pull/2193) | #2192 Look up the FBE version in its own namespace | open |
| [#2192](https://github.com/zerocracy/fbe/issues/2192) | A host application defining VERSION prevents Fbe::VERSION from loading | open |
| [#2191](https://github.com/zerocracy/fbe/pull/2191) | Anchor both ends of a collection window to its recorded instant | open |
| [#2190](https://github.com/zerocracy/fbe/pull/2190) | Stop expired judge iterations before checking GitHub quota | closed unmerged |
| [#2189](https://github.com/zerocracy/fbe/pull/2189) | Append review-comment pages to an owned result array | open |
| [#2188](https://github.com/zerocracy/fbe/pull/2188) | Reuse a named value class for project management plan properties | open |
| [#2187](https://github.com/zerocracy/fbe/pull/2187) | Recognize follow projections only in query expressions | open |
| [#2186](https://github.com/zerocracy/fbe/pull/2186) | Reuse a Sawyer agent for resources from the same testing client | **merged** |
| [#2185](https://github.com/zerocracy/fbe/pull/2185) | Expose distinct release URLs and node IDs in the testing client | **merged** |
| [#2184](https://github.com/zerocracy/fbe/pull/2184) | Resolve unqualified commit-count branches under refs/heads | open |
| [#2183](https://github.com/zerocracy/fbe/pull/2183) | Keep second-precision GitHub searches inside the requested time window | closed unmerged |
| [#2182](https://github.com/zerocracy/fbe/pull/2182) | Omit unused commit IDs from the repository statistics query | open |
| [#2181](https://github.com/zerocracy/fbe/pull/2181) | Avoid reparsing tombstone ranges for every index in a batch | open |
| [#2179](https://github.com/zerocracy/fbe/pull/2179) | Count distinct request URLs before abbreviating the GitHub trace | closed unmerged |
| [#2178](https://github.com/zerocracy/fbe/pull/2178) | Validate each repository and branch tuple before counting commits | open |
| [#2177](https://github.com/zerocracy/fbe/pull/2177) | #2176 Preserve archived, empty and owner fixtures across repository name casing | open |
| [#2176](https://github.com/zerocracy/fbe/issues/2176) | Fake repository classification changes with the casing of its name | open |
| [#2175](https://github.com/zerocracy/fbe/pull/2175) | Show the issue and pull data actually returned by FakeOctokit | open |
| [#2174](https://github.com/zerocracy/fbe/pull/2174) | #2173 Scan a renamed or transferred repository once | open |
| [#2173](https://github.com/zerocracy/fbe/issues/2173) | A repository listed under its old and current owner is scanned twice | open |
| [#2172](https://github.com/zerocracy/fbe/pull/2172) | #2171 Isolate fresh rate-limit responses from the cached copy | open |
| [#2171](https://github.com/zerocracy/fbe/issues/2171) | Changes to the first rate-limit response corrupt subsequent cached reads | open |
| [#2170](https://github.com/zerocracy/fbe/pull/2170) | #2169 Build the package manifest from the gem checkout | open |
| [#2169](https://github.com/zerocracy/fbe/issues/2169) | Loading the gemspec from a different checkout packages files from that checkout | open |
| [#2168](https://github.com/zerocracy/fbe/pull/2168) | #2167 Return an empty comparison when both simulated refs are identical | open |
| [#2167](https://github.com/zerocracy/fbe/issues/2167) | The simulated compare endpoint invents file changes between a ref and itself | open |
| [#2166](https://github.com/zerocracy/fbe/pull/2166) | #2165 Count full query strings before shortening the trace display | open |
| [#2165](https://github.com/zerocracy/fbe/issues/2165) | Trace statistics merge different URLs when their shortened query strings match | open |
| [#2164](https://github.com/zerocracy/fbe/pull/2164) | #2163 Read the core quota from the resources object | open |
| [#2163](https://github.com/zerocracy/fbe/issues/2163) | Core quota tracking misses the remaining count under resources.core | open |
| [#2143](https://github.com/zerocracy/fbe/pull/2143) | #2139 Recognize structured JSON media types in 403 diagnostics | open |
| [#2142](https://github.com/zerocracy/fbe/pull/2142) | #2138 Retry interrupted GraphQL reads after a connection reset or EOF | open |
| [#2141](https://github.com/zerocracy/fbe/pull/2141) | #2135 Keep non-default ports in GitHub API trace URLs | open |
| [#2140](https://github.com/zerocracy/fbe/pull/2140) | #2132 Recognize the GitHub Enterprise Server REST path prefix in quota tracking | open |
| [#2139](https://github.com/zerocracy/fbe/issues/2139) | A 403 carrying the GitHub vendor JSON media type loses its compact diagnostic | open |
| [#2138](https://github.com/zerocracy/fbe/issues/2138) | GraphQL queries abort after a single dropped TCP connection | open |
| [#2135](https://github.com/zerocracy/fbe/issues/2135) | HTTP requests to different ports are merged into one GitHub API trace entry | open |
| [#2132](https://github.com/zerocracy/fbe/issues/2132) | The quota middleware charges Enterprise search requests to the core bucket | open |
| [#2131](https://github.com/zerocracy/fbe/issues/2131) | A batched review query conflicts when it asks for two pages of the same pull request | open |
| [#2130](https://github.com/zerocracy/fbe/issues/2130) | Commit statistics include a commit from before the start of a fractional time window | open |
| [#2129](https://github.com/zerocracy/fbe/issues/2129) | The fake shellcheck workflow reports an event GitHub Actions never emits | open |
| [#2128](https://github.com/zerocracy/fbe/issues/2128) | The same simulated release changes its publication time between list and detail requests | open |
| [#2122](https://github.com/zerocracy/fbe/issues/2122) | Different logical award conditions publish identical bylaw text | open |
| [#2120](https://github.com/zerocracy/fbe/issues/2120) | Hash-form overwrite coverage misses loss of repeated observations from an untouched property | open |
| [#2118](https://github.com/zerocracy/fbe/issues/2118) | The issue creation search counts items created before a fractional start time | open |
| [#2116](https://github.com/zerocracy/fbe/issues/2116) | The fake Octokit search returns an issue when the query asks for pull requests using is:pr | open |
| [#2114](https://github.com/zerocracy/fbe/pull/2114) | #1760: Cover contribution size boundaries and published reward wording | **merged** |
| [#2113](https://github.com/zerocracy/fbe/pull/2113) | #2112: Reuse successful owner listings across wildcard masks | **merged** |
| [#2112](https://github.com/zerocracy/fbe/issues/2112) | Wildcard masks can lose repositories already returned by the same owner listing | closed |
| [#2111](https://github.com/zerocracy/fbe/pull/2111) | #2110: Preserve a cache entry refreshed after a corrupt read | **merged** |
| [#2110](https://github.com/zerocracy/fbe/issues/2110) | A failed read of a corrupt cache entry deletes a newer replacement | closed |
| [#2109](https://github.com/zerocracy/fbe/pull/2109) | #2108: Give simulated repository events distinct IDs across repositories | **merged** |
| [#2108](https://github.com/zerocracy/fbe/issues/2108) | Fake repository events collide when multiple repositories are scanned | closed |
| [#2085](https://github.com/zerocracy/fbe/pull/2085) | #2078 Honor quoted Cache-Control age arguments | **merged** |
| [#2084](https://github.com/zerocracy/fbe/pull/2084) | #2075 Filter and paginate simulated repository workflow runs | **merged** |
| [#2083](https://github.com/zerocracy/fbe/pull/2083) | #2080 Log decoded JSON forbidden responses at the warning level | **merged** |
| [#2082](https://github.com/zerocracy/fbe/pull/2082) | #2077 Apply the review cutoff to simulated pull request discovery | **merged** |
| [#2081](https://github.com/zerocracy/fbe/pull/2081) | #2076 Scope the resolved conversation fixture to its owning pull request | **merged** |
| [#2080](https://github.com/zerocracy/fbe/issues/2080) | Decoded JSON 403 responses are reported as errors instead of warnings | closed |
| [#2079](https://github.com/zerocracy/fbe/pull/2079) | #2073 Filter simulated milestones by the requested state | **merged** |
| [#2078](https://github.com/zerocracy/fbe/issues/2078) | Quoted cache ages bypass the configured minimum freshness | closed |
| [#2077](https://github.com/zerocracy/fbe/issues/2077) | Fake review discovery includes pull requests last reviewed before the cutoff | closed |
| [#2076](https://github.com/zerocracy/fbe/issues/2076) | The fake assigns the same resolved thread to unrelated pull requests | closed |
| [#2075](https://github.com/zerocracy/fbe/issues/2075) | The simulated workflow listing counts runs outside the requested creation window | closed |
| [#2074](https://github.com/zerocracy/fbe/pull/2074) | #1835 Exercise the request counter and cached response headers | **merged** |
| [#2073](https://github.com/zerocracy/fbe/issues/2073) | The simulated closed-milestone listing returns open milestones | closed |
| [#2072](https://github.com/zerocracy/fbe/pull/2072) | #1844 Cover SQLite cache version and recovery boundaries | **merged** |
| [#2071](https://github.com/zerocracy/fbe/pull/2071) | #1763 Cover the cap and deductions in bug-fix bills | **merged** |
| [#2070](https://github.com/zerocracy/fbe/pull/2070) | #1730 Cover the empty repository option and wildcard boundaries | **merged** |
| [#2069](https://github.com/zerocracy/fbe/pull/2069) | #1729 Exercise iteration stops and duplicate progress markers across passes | **merged** |
| [#2068](https://github.com/zerocracy/fbe/pull/2068) | #1725 Cover float PMP values and properties of XML-defined areas | **merged** |
| [#2013](https://github.com/zerocracy/fbe/pull/2013) | #1556: Retry transient GraphQL query failures without replaying mutations | **merged** |
| [#2012](https://github.com/zerocracy/fbe/pull/2012) | #1380: expose review authors and states | **merged** |
| [#2009](https://github.com/zerocracy/fbe/pull/2009) | #1912: validate the project name before entering a valve | **merged** |

## yegor256/judges

| | Title | State |
| --- | --- | --- |
| [#1627](https://github.com/yegor256/judges/pull/1627) | #1626: Check the warning and HTML when only one print asset loads | open |
| [#1626](https://github.com/yegor256/judges/issues/1626) | The print tests miss a warning that names the wrong file after a partial asset failure | open |
| [#1625](https://github.com/yegor256/judges/pull/1625) | #1624: Check rejected durable locks in both file transfer commands | open |
| [#1624](https://github.com/yegor256/judges/issues/1624) | The upload and download tests allow an unlock after the server refuses a durable lock | open |
| [#1623](https://github.com/yegor256/judges/pull/1623) | #1622: Enable ESLint’s recommended checks for Node test modules | open |
| [#1622](https://github.com/yegor256/judges/issues/1622) | ESLint accepts unused variables in the Node test module | open |
| [#1621](https://github.com/yegor256/judges/pull/1621) | #1620: Check both library path errors when constructing the judge collection | open |
| [#1620](https://github.com/yegor256/judges/issues/1620) | The discovery tests allow an ordinary file as the library directory | open |
| [#1619](https://github.com/yegor256/judges/pull/1619) | #1618: Check each log for a single warning after a failed unlock | open |
| [#1618](https://github.com/yegor256/judges/issues/1618) | Unlock warnings can disappear from the judge log or appear twice without failing the command tests | open |
| [#1617](https://github.com/yegor256/judges/pull/1617) | #1616: Test numeric sorters on both sides of a text column | open |
| [#1616](https://github.com/yegor256/judges/issues/1616) | The Node tests pass if only the first numeric column gets an exact sorter | open |
| [#1615](https://github.com/yegor256/judges/pull/1615) | #1614: Recheck the selected job under the name lock before downloading its facts | open |
| [#1614](https://github.com/yegor256/judges/issues/1614) | Judges::Pull can replace local facts with a job superseded before the name is locked | open |
| [#1613](https://github.com/yegor256/judges/pull/1613) | #1612: Keep the local factbase intact when a successful job returns a truncated download | open |
| [#1612](https://github.com/yegor256/judges/issues/1612) | Judges::Pull tests allow a truncated download to overwrite the local factbase | open |
| [#1611](https://github.com/yegor256/judges/pull/1611) | #907: Check both output directories before the first factbase read | open |
| [#1610](https://github.com/yegor256/judges/pull/1610) | #1609: Check the first equals sign in options with a query string, an empty label and a flag | open |
| [#1609](https://github.com/yegor256/judges/issues/1609) | Judges::Options tests allow a query string to be cut off and an empty option to become a flag | open |
| [#1608](https://github.com/yegor256/judges/pull/1608) | #1607: Reject repeated keys within each merged YAML mapping | open |
| [#1607](https://github.com/yegor256/judges/issues/1607) | judges import silently drops a duplicate property inside an inline YAML merge | open |
| [#1606](https://github.com/yegor256/judges/pull/1606) | #1605: Check that an empty download clears the previous local contents | open |
| [#1605](https://github.com/yegor256/judges/issues/1605) | Judges::Download tests pass when a zero-byte durable leaves old contents on disk | open |
| [#1604](https://github.com/yegor256/judges/pull/1604) | #1603: Check that logged eval keeps existing facts and persists edits | open |
| [#1603](https://github.com/yegor256/judges/issues/1603) | The Judges::Eval logging test can pass after losing the existing or newly inserted fact | open |
| [#1602](https://github.com/yegor256/judges/pull/1602) | #1601: Check both category filters in a single test run | open |
| [#1601](https://github.com/yegor256/judges/issues/1601) | Judges::Test lacks a command test for simultaneous category filters on YAML lists | open |
| [#1600](https://github.com/yegor256/judges/pull/1600) | #1599: Check fixed judge positions after an update with a shuffle prefix | open |
| [#1599](https://github.com/yegor256/judges/issues/1599) | The update tests miss a dropped shuffle prefix when running the judges | open |
| [#1598](https://github.com/yegor256/judges/pull/1598) | #1597: Report empty property lists when preparing test facts | open |
| [#1597](https://github.com/yegor256/judges/issues/1597) | A test pack can pass after dropping an empty property list from its input | open |
| [#1595](https://github.com/yegor256/judges/pull/1595) | #1594: Verify that push stops at a lock conflict without calling unlock | open |
| [#1594](https://github.com/yegor256/judges/issues/1594) | The push tests allow an unlock after a rejected lock attempt | open |
| [#1593](https://github.com/yegor256/judges/pull/1593) | #1592: Check the working directory seen by the next pack after a failed assertion | open |
| [#1592](https://github.com/yegor256/judges/issues/1592) | The directory cleanup test misses a failing assertion script | open |
| [#1591](https://github.com/yegor256/judges/pull/1591) | #1590: Check log isolation and replay time in Judge#with_loog | open |
| [#1590](https://github.com/yegor256/judges/issues/1590) | The tests pass if Judge#with_loog redirects the original log or resets the epoch | open |
| [#1589](https://github.com/yegor256/judges/pull/1589) | #1588: Test both ways of raising PrettyException and retain the Octokit response | open |
| [#1588](https://github.com/yegor256/judges/issues/1588) | The PrettyException tests pass when raising with an explicit message discards it | open |
| [#1587](https://github.com/yegor256/judges/pull/1587) | #1586: Keep temporary trim row numbers out of user queries in the command tests | open |
| [#1586](https://github.com/yegor256/judges/issues/1586) | A trim query can see the internal row number without failing the current tests | open |
| [#1585](https://github.com/yegor256/judges/pull/1585) | #1584: Check changes per judge when a skipped cycle has no churn | open |
| [#1584](https://github.com/yegor256/judges/issues/1584) | Statistics tests allow a skipped cycle to erase measured churn | open |
| [#1583](https://github.com/yegor256/judges/pull/1583) | #1582: Verify the bytes delivered to the import callback | open |
| [#1582](https://github.com/yegor256/judges/issues/1582) | Impex tests let an import callback receive re-encoded bytes or rejected input | open |
| [#1581](https://github.com/yegor256/judges/pull/1581) | #1580: Forward keywords when an option falls back to an Object method | open |
| [#1580](https://github.com/yegor256/judges/issues/1580) | Judges::Options loses the freeze keyword when forwarding clone | open |
| [#1579](https://github.com/yegor256/judges/pull/1579) | #1578: Distinguish a caller exception from an error during Pull | open |
| [#1578](https://github.com/yegor256/judges/issues/1578) | Pull reports success on an unlock failure inside a caller rescue block | open |
| [#1577](https://github.com/yegor256/judges/pull/1577) | #1576: Check the order of outcomes for each judge as its counts change | open |
| [#1576](https://github.com/yegor256/judges/issues/1576) | The statistics tests let an earlier, rarer outcome lead the frequency report | open |
| [#1575](https://github.com/yegor256/judges/pull/1575) | #1574: Check the stored durable marker independently of the current implementation | open |
| [#1574](https://github.com/yegor256/judges/issues/1574) | Upload and download tests accept a marker change that makes existing incomplete durables look finished | open |
| [#1573](https://github.com/yegor256/judges/pull/1573) | #1572: Count identified facts across repeats of a mixed test pack | open |
| [#1572](https://github.com/yegor256/judges/issues/1572) | The repeat tests let anonymous inputs consume _id numbers in a test pack | open |
| [#1571](https://github.com/yegor256/judges/pull/1571) | #1570: Check the order of test durations before formatting the summary | open |
| [#1570](https://github.com/yegor256/judges/issues/1570) | The test summary checks allow timings to be sorted as text or rounded too early | open |
| [#1569](https://github.com/yegor256/judges/pull/1569) | #1568: Exercise update statistics on both sides of the remaining-time check | open |
| [#1568](https://github.com/yegor256/judges/issues/1568) | The update tests miss a skipped judge in the timeout statistics | open |
| [#1567](https://github.com/yegor256/judges/pull/1567) | #1566: Check that extra CLI paths leave the destination bytes unchanged | open |
| [#1566](https://github.com/yegor256/judges/issues/1566) | The CLI scenarios allow trim, join and import to ignore extra file arguments | open |
| [#1565](https://github.com/yegor256/judges/pull/1565) | #1564: Check timestamp ties and refreshes with automatic print paths | open |
| [#1564](https://github.com/yegor256/judges/issues/1564) | Print tests miss both ways to rebuild a report with a matching cache stamp | closed |
| [#1563](https://github.com/yegor256/judges/pull/1563) | #1562: Verify repeated judge selections in the saved update result | open |
| [#1562](https://github.com/yegor256/judges/issues/1562) | The update CLI tests miss a lost second --judge selection | open |
| [#1561](https://github.com/yegor256/judges/pull/1561) | #1560: Read the selected XML rows in the print scenarios | open |
| [#1560](https://github.com/yegor256/judges/issues/1560) | The XML query scenario prints YAML and never checks the selected facts | open |
| [#1559](https://github.com/yegor256/judges/pull/1559) | #1558: Check deletion counts across update statistics, summary and churn | open |
| [#1558](https://github.com/yegor256/judges/issues/1558) | The update tests miss lost deletions in the summary and churn file | open |
| [#1557](https://github.com/yegor256/judges/pull/1557) | #1556: Reopen a factbase after trim removes every fact | open |
| [#1556](https://github.com/yegor256/judges/issues/1556) | The trim checks can pass with the last deleted fact still on disk | open |
| [#1555](https://github.com/yegor256/judges/pull/1555) | #1554: Check boosted order against the same shuffle without the boost | open |
| [#1554](https://github.com/yegor256/judges/issues/1554) | A valid shuffle can fail the boost test when the remaining names happen to be sorted | open |
| [#1553](https://github.com/yegor256/judges/pull/1553) | #1552: Check ID allocation across a mix of identified and anonymous facts | open |
| [#1552](https://github.com/yegor256/judges/issues/1552) | Join tests leave a gap in numbering when incoming rows have optional IDs | open |
| [#1551](https://github.com/yegor256/judges/pull/1551) | #1550: Exercise print freshness with a newer input and a timestamp tie | open |
| [#1550](https://github.com/yegor256/judges/issues/1550) | Print tests miss a newer factbase with unchanged bytes and a matching cache key | open |
| [#1549](https://github.com/yegor256/judges/pull/1549) | #1548: Check that pull leaves local files alone for an absent remote name | open |
| [#1548](https://github.com/yegor256/judges/issues/1548) | Pull tests do not protect the local file when the remote name is absent | open |
| [#1547](https://github.com/yegor256/judges/pull/1547) | #1546: Ignore blank fields in judge category filters | open |
| [#1546](https://github.com/yegor256/judges/issues/1546) | A blank category list in `judges test --enable` hides failing packs | open |
| [#1544](https://github.com/yegor256/judges/pull/1544) | #1543 Resolve each library file directly against its directory | **merged** |
| [#1543](https://github.com/yegor256/judges/issues/1543) | The complexity check fails in Judge#run when resolving library paths | closed |
| [#1537](https://github.com/yegor256/judges/pull/1537) | #1536 Keep setup time from deciding the update timer tests | **merged** |
| [#1536](https://github.com/yegor256/judges/issues/1536) | Slow setup makes two update timer tests fail on Windows before the intended deadline checks | closed |
| [#1535](https://github.com/yegor256/judges/pull/1535) | #1534 Keep local conversions of the update epoch inside each judge | **merged** |
| [#1534](https://github.com/yegor256/judges/issues/1534) | Formatting the epoch in one time zone changes the date seen by later judges | closed |
| [#1533](https://github.com/yegor256/judges/pull/1533) | #1532 Restore the calling judge’s context after a nested run | open |
| [#1532](https://github.com/yegor256/judges/issues/1532) | Calling a second judge clears the factbase of the caller | open |
| [#1531](https://github.com/yegor256/judges/pull/1531) | #1530 Match expected failures against the full Octokit message | open |
| [#1530](https://github.com/yegor256/judges/issues/1530) | expected_failure can match an ellipsis added by the logger and miss the actual server error | open |
| [#1529](https://github.com/yegor256/judges/pull/1529) | #1528 Resolve relative Ruby imports from the eval invocation directory | **merged** |
| [#1528](https://github.com/yegor256/judges/issues/1528) | judges eval cannot resolve a relative Ruby helper from the working directory | closed |
| [#1527](https://github.com/yegor256/judges/pull/1527) | #1526 Continue the join counter when existing facts also carry text IDs | open |
| [#1526](https://github.com/yegor256/judges/issues/1526) | Joining a factbase that contains text IDs fails before copying the new facts | open |
| [#1525](https://github.com/yegor256/judges/pull/1525) | #1524 Keep colliding test names distinct in the summary table | open |
| [#1524](https://github.com/yegor256/judges/issues/1524) | Two test packs can appear under one name with opposite results in the summary | open |
| [#1523](https://github.com/yegor256/judges/pull/1523) | #1522 Validate repeat counts before converting them to integers | **merged** |
| [#1522](https://github.com/yegor256/judges/issues/1522) | A YAML timestamp in repeat silently determines the number of input facts | closed |
| [#1521](https://github.com/yegor256/judges/pull/1521) | #1520 Reject library loading errors before matching expected judge failures | open |
| [#1520](https://github.com/yegor256/judges/issues/1520) | A library error can make a test pass before the judge runs | open |
| [#1519](https://github.com/yegor256/judges/pull/1519) | #1518 Refresh XML and HTML reports when the loaded Factbase version changes | **merged** |
| [#1518](https://github.com/yegor256/judges/issues/1518) | Changing --factbase leaves the old library version in cached XML | closed |
| [#1517](https://github.com/yegor256/judges/pull/1517) | #1516 Apply ASCII conversion to the final CLI command error | open |
| [#1516](https://github.com/yegor256/judges/issues/1516) | The final CLI error still contains Unicode when --ascii is set | open |
| [#1515](https://github.com/yegor256/judges/pull/1515) | #1514 Distinguish a judge’s own timeout from the test pack deadline | **merged** |
| [#1514](https://github.com/yegor256/judges/issues/1514) | A judge’s own read timeout is reported as expiry of a 30-second test deadline | closed |
| [#1513](https://github.com/yegor256/judges/pull/1513) | #1512 Give repeated test facts independent copies of input values | **merged** |
| [#1512](https://github.com/yegor256/judges/issues/1512) | In-place edits to one repeated test fact change the other copies | closed |
| [#1511](https://github.com/yegor256/judges/pull/1511) | #1510 Protect judge and library source files from churn output | open |
| [#1510](https://github.com/yegor256/judges/issues/1510) | A successful update can replace the judge it just ran with churn counters | open |
| [#1509](https://github.com/yegor256/judges/pull/1509) | #1508 Keep a hard-linked backup intact when replacing a downloaded durable | **merged** |
| [#1508](https://github.com/yegor256/judges/issues/1508) | Downloading a durable can overwrite a hard-linked backup when TMPDIR is on another filesystem | closed |
| [#1507](https://github.com/yegor256/judges/pull/1507) | #1506 Detect duplicate properties in individual test input facts | open |
| [#1506](https://github.com/yegor256/judges/issues/1506) | A duplicate property in a test input fact silently replaces its first value | open |
| [#1503](https://github.com/yegor256/judges/pull/1503) | #1502 Keep local HTML checks independent of W3C temporary redirects | **merged** |
| [#1502](https://github.com/yegor256/judges/issues/1502) | A repeated HTTP 307 from the W3C validator breaks the HTML report test | closed |
| [#1497](https://github.com/yegor256/judges/pull/1497) | #1496 Forward keyword arguments to logger extensions in ASCII mode | **merged** |
| [#1496](https://github.com/yegor256/judges/issues/1496) | The ASCII wrapper advertises a logger method but loses its required keyword | closed |
| [#1495](https://github.com/yegor256/judges/pull/1495) | #1494 Report empty property lists before appending YAML facts | open |
| [#1494](https://github.com/yegor256/judges/issues/1494) | An imported YAML property with an empty list disappears from the saved fact | open |
| [#1493](https://github.com/yegor256/judges/pull/1493) | #1492 Limit the polling pause to the remaining job wait time | **merged** |
| [#1492](https://github.com/yegor256/judges/issues/1492) | Pull sleeps another second even when the status request has already used the whole wait budget | closed |
| [#1491](https://github.com/yegor256/judges/pull/1491) | #1490 Keep the original option strings until the first lookup | **merged** |
| [#1490](https://github.com/yegor256/judges/issues/1490) | Changing a supplied string after construction silently changes a judge option | closed |
| [#1489](https://github.com/yegor256/judges/pull/1489) | #1488 Print the matching rows even when other facts share their IDs | open |
| [#1488](https://github.com/yegor256/judges/issues/1488) | Filtering a report by property drops a matching row if a rejected fact shares its ID | open |
| [#1484](https://github.com/yegor256/judges/pull/1484) | #1483 Trim property names in the HTML hidden and highlighted lists | open |
| [#1483](https://github.com/yegor256/judges/issues/1483) | Allow spaces around property names in the hidden and highlighted lists of HTML reports | open |
| [#1480](https://github.com/yegor256/judges/pull/1480) | #1479 Keep events that share an ID with the previous summary during update | **merged** |
| [#1479](https://github.com/yegor256/judges/issues/1479) | Replacing a summary during update deletes events with the same ID | closed |
| [#1478](https://github.com/yegor256/judges/pull/1478) | #1477 Restore the working directory after each judge invoked by test | open |
| [#1477](https://github.com/yegor256/judges/issues/1477) | A test prerequisite that changes directory prevents the next judge from loading | open |
| [#1476](https://github.com/yegor256/judges/pull/1476) | #1475 Reject empty expected failure patterns in judge test packs | **merged** |
| [#1475](https://github.com/yegor256/judges/issues/1475) | An empty item in expected_failure makes any exception pass a judge test | closed |
| [#1474](https://github.com/yegor256/judges/pull/1474) | #1473 Reject false XPath passes after XML recovery in judge tests | **merged** |
| [#1473](https://github.com/yegor256/judges/issues/1473) | XPath expectations can pass on a value changed by XML error recovery | closed |
| [#1472](https://github.com/yegor256/judges/pull/1472) | #1471 Sort large integers exactly alongside floats in HTML reports | **merged** |
| [#1471](https://github.com/yegor256/judges/issues/1471) | A decimal value breaks the ordering of large integers in an HTML report | closed |
| [#1470](https://github.com/yegor256/judges/pull/1470) | #1469 Preserve lazy logger messages in ASCII mode | **merged** |
| [#1469](https://github.com/yegor256/judges/issues/1469) | ASCII logging rejects lazy messages and discards blocks with a program name | closed |
| [#1466](https://github.com/yegor256/judges/pull/1466) | #1465 Load only regular Ruby files from the judge library directory | **merged** |
| [#1465](https://github.com/yegor256/judges/issues/1465) | A directory named `archive.rb` in `--lib` prevents a judge from loading its helpers | closed |
| [#1464](https://github.com/yegor256/judges/pull/1464) | #1463 Keep edits to returned option hashes and strings local to the caller | **merged** |
| [#1463](https://github.com/yegor256/judges/issues/1463) | Editing an options hash or string changes the settings seen by later judges | closed |
| [#1462](https://github.com/yegor256/judges/pull/1462) | #1461 Advance a large whole-number ID counter with integer arithmetic in `join` | **merged** |
| [#1461](https://github.com/yegor256/judges/issues/1461) | `judges join` assigns the same ID to multiple facts when the maximum is `2**53` as a float | closed |
| [#1460](https://github.com/yegor256/judges/pull/1460) | #1459 Honor quoted `false` when deciding whether to check every test run | **merged** |
| [#1459](https://github.com/yegor256/judges/issues/1459) | Quoted `assert_once: "false"` lets a failing intermediate run pass | closed |
| [#1458](https://github.com/yegor256/judges/pull/1458) | #1457 Recheck the churn destination after exporting a new factbase | **merged** |
| [#1457](https://github.com/yegor256/judges/issues/1457) | A dangling `--churn` symlink can overwrite a newly created factbase | closed |
| [#1456](https://github.com/yegor256/judges/pull/1456) | #1455 Remove only the rows selected by `trim` even without unique IDs | **merged** |
| [#1455](https://github.com/yegor256/judges/issues/1455) | `judges trim` removes unselected rows when `_id` is missing or shared | closed |
| [#1454](https://github.com/yegor256/judges/pull/1454) | #1453 Check YAML property names for duplicates within each imported fact | **merged** |
| [#1453](https://github.com/yegor256/judges/issues/1453) | `judges import` silently discards the first value of a repeated property within a YAML fact | closed |
| [#1452](https://github.com/yegor256/judges/pull/1452) | #1451 Reject a `print` cache sidecar that points to the report | **merged** |
| [#1451](https://github.com/yegor256/judges/issues/1451) | `judges print` can replace a JSON report with its own cache digest | closed |
| [#1450](https://github.com/yegor256/judges/pull/1450) | #1449 Restore the working directory before exporting a factbase in `eval` | **merged** |
| [#1449](https://github.com/yegor256/judges/issues/1449) | An expression that changes directory redirects the export of `judges eval` | closed |
| [#1443](https://github.com/yegor256/judges/pull/1443) | Restore the environment after test-pack assertion scripts | **merged** |
| [#1432](https://github.com/yegor256/judges/pull/1432) | Report bytes transferred when reading or writing a factbase stream | **merged** |
| [#1431](https://github.com/yegor256/judges/pull/1431) | Keep data exports cached when only HTML presentation options change | **merged** |
| [#1430](https://github.com/yegor256/judges/pull/1430) | Preserve an existing factbase when an import contains no facts | **merged** |
| [#1429](https://github.com/yegor256/judges/pull/1429) | Report duplicate top-level keys in test pack YAML | open |
| [#1428](https://github.com/yegor256/judges/pull/1428) | Restore the working directory after a test pack’s assertion scripts | **merged** |
| [#1427](https://github.com/yegor256/judges/pull/1427) | Reject fractional test runs before evaluating a pack | **merged** |
| [#1426](https://github.com/yegor256/judges/pull/1426) | Avoid an extra filter pass when printing the whole factbase | open |
| [#1425](https://github.com/yegor256/judges/pull/1425) | Skip XML serialization when a judge pack has no XPath expectations | **merged** |
| [#1424](https://github.com/yegor256/judges/pull/1424) | Label the memory reported by --hello in MiB | **merged** |
| [#1423](https://github.com/yegor256/judges/pull/1423) | Reject fractional repeat counts in judge packs | **merged** |
| [#1422](https://github.com/yegor256/judges/pull/1422) | Ignore fixture directories when discovering YAML test packs | **merged** |
| [#1421](https://github.com/yegor256/judges/pull/1421) | Run test packs that explicitly set skip to quoted false | **merged** |
| [#1420](https://github.com/yegor256/judges/pull/1420) | Document single test-pack selection in CLI help | **merged** |
| [#1419](https://github.com/yegor256/judges/pull/1419) | Measure judge test-pack durations with the monotonic clock | **merged** |
| [#1418](https://github.com/yegor256/judges/pull/1418) | Name the catch-all properties column in HTML fact reports | **merged** |
| [#1392](https://github.com/yegor256/judges/pull/1392) | #1391 Check that a rejected YAML batch leaves the destination intact | **merged** |
| [#1391](https://github.com/yegor256/judges/issues/1391) | Import tests miss a partial batch written before a later value is rejected | closed |
| [#1390](https://github.com/yegor256/judges/pull/1390) | #1389 Sort large integers exactly in HTML reports | **merged** |
| [#1389](https://github.com/yegor256/judges/issues/1389) | HTML report sorts distinct 64-bit integers as equal | closed |
| [#1388](https://github.com/yegor256/judges/pull/1388) | #1387 Document Ruby 3.3 as the minimum for contributors | **merged** |
| [#1387](https://github.com/yegor256/judges/issues/1387) | Contributor setup fails on the documented Ruby 3.2 after the Cucumber 12 upgrade | closed |
| [#1386](https://github.com/yegor256/judges/pull/1386) | #1385 Give the lifetime interruption test time to start its judge | **merged** |
| [#1385](https://github.com/yegor256/judges/issues/1385) | The lifetime interruption test skips its judge after 38 ms of setup | closed |
| [#1382](https://github.com/yegor256/judges/pull/1382) | Preserve line breaks in HTML report strings | **merged** |
| [#1381](https://github.com/yegor256/judges/issues/1381) | HTML reports collapse line breaks inside visible string properties | closed |
| [#1371](https://github.com/yegor256/judges/pull/1371) | #1370: Stamp print reports from the bytes that produced them | **merged** |
| [#1370](https://github.com/yegor256/judges/issues/1370) | Print can cache output under a factbase revision it did not render | closed |
| [#1369](https://github.com/yegor256/judges/pull/1369) | #1368: Check for the incomplete-transfer marker before updating a durable | **merged** |
| [#1368](https://github.com/yegor256/judges/issues/1368) | Upload accepts the incomplete-transfer marker as a durable payload | closed |
| [#1367](https://github.com/yegor256/judges/pull/1367) | #1366: Protect the options file when writing churn | **merged** |
| [#1366](https://github.com/yegor256/judges/issues/1366) | Churn output overwrites a configuration file that resolves to the same path | closed |

## zerocracy/baza.rb

| | Title | State |
| --- | --- | --- |
| [#822](https://github.com/zerocracy/baza.rb/pull/822) | #821: Align the fake durable tests with zero-byte file support | open |
| [#821](https://github.com/zerocracy/baza.rb/issues/821) | Two test_fake.rb assertions still require zero-byte durables to fail after #592 | open |
| [#819](https://github.com/zerocracy/baza.rb/pull/819) | #818: Cover the durable upload limit with adjacent UTF-8 file sizes | open |
| [#818](https://github.com/zerocracy/baza.rb/issues/818) | Tests let the durable upload limit count characters instead of bytes | open |
| [#817](https://github.com/zerocracy/baza.rb/pull/817) | #816: Check job identity across interleaved reads of jobs 1 and 2 | open |
| [#816](https://github.com/zerocracy/baza.rb/issues/816) | The client tests let pull and finished? read the next job | open |
| [#815](https://github.com/zerocracy/baza.rb/pull/815) | #814: Check the last allowed character and the first rejected length in both product lookups | open |
| [#814](https://github.com/zerocracy/baza.rb/issues/814) | The lookup tests let both product queries send 33-character names to Baza | open |
| [#813](https://github.com/zerocracy/baza.rb/pull/813) | #812: Exercise the decoded size limit through a factbase pull | open |
| [#812](https://github.com/zerocracy/baza.rb/issues/812) | The download tests accept a client that refuses a factbase exactly at the gzip size limit | open |
| [#811](https://github.com/zerocracy/baza.rb/pull/811) | #810: Read back every compressed chunk of a job, including its terminator | **merged** |
| [#810](https://github.com/zerocracy/baza.rb/issues/810) | The compressed push tests miss a lost chunk number on the wire | closed |
| [#809](https://github.com/zerocracy/baza.rb/pull/809) | #808: Read back the durable placement form from a loopback server | open |
| [#808](https://github.com/zerocracy/baza.rb/issues/808) | The durable_place tests accept a local path in the multipart file field | open |
| [#807](https://github.com/zerocracy/baza.rb/pull/807) | #806: Reassemble a compressed durable from the recorded chunk bodies | **merged** |
| [#806](https://github.com/zerocracy/baza.rb/issues/806) | Compressed upload tests do not reconstruct the durable from its PUT bodies | closed |
| [#804](https://github.com/zerocracy/baza.rb/pull/804) | #803 Decode each gzip coding in a download | open |
| [#803](https://github.com/zerocracy/baza.rb/issues/803) | pull returns compressed bytes for a response with two gzip codings | open |
| [#802](https://github.com/zerocracy/baza.rb/pull/802) | #801 Report the file size and acknowledged bodies across upload retries | **merged** |
| [#801](https://github.com/zerocracy/baza.rb/issues/801) | The upload log loses the acknowledged prefix when resuming at chunk one | closed |
| [#792](https://github.com/zerocracy/baza.rb/pull/792) | #791 Keep the valve computation outside the timing helper | open |
| [#791](https://github.com/zerocracy/baza.rb/issues/791) | A missing catch in a valve block is mistaken for a successful computation | open |
| [#790](https://github.com/zerocracy/baza.rb/pull/790) | #789 Keep a single known length across partial downloads | open |
| [#789](https://github.com/zerocracy/baza.rb/issues/789) | Two valid partial responses with different totals are combined into a successful download | open |
| [#786](https://github.com/zerocracy/baza.rb/pull/786) | #785 Release the local HTTP fixture’s sockets and worker on exceptional exits | open |
| [#785](https://github.com/zerocracy/baza.rb/issues/785) | The local HTTP test fixture keeps listening after a test fails before connecting | open |
| [#784](https://github.com/zerocracy/baza.rb/pull/784) | #783 Read cached plain-text valve results as UTF-8 when valid | open |
| [#783](https://github.com/zerocracy/baza.rb/issues/783) | A cached UTF-8 valve result compares unequal to the original text | open |
| [#782](https://github.com/zerocracy/baza.rb/pull/782) | #781 Preserve the explicit HTTPS port when building the API URI | open |
| [#781](https://github.com/zerocracy/baza.rb/issues/781) | HTTPS requests ignore an explicitly configured TCP port of 80 | open |
| [#780](https://github.com/zerocracy/baza.rb/pull/780) | #779 Include job metadata in the push Pact | open |
| [#779](https://github.com/zerocracy/baza.rb/issues/779) | The push Pact omits the metadata header used for job creation | open |
| [#778](https://github.com/zerocracy/baza.rb/pull/778) | #777 Check the value of the Codecov upload failure flag | open |
| [#777](https://github.com/zerocracy/baza.rb/issues/777) | The coverage workflow test accepts a quoted false upload flag | open |
| [#776](https://github.com/zerocracy/baza.rb/pull/776) | #775 Check the documented product lock conflict in the consumer Pact | open |
| [#775](https://github.com/zerocracy/baza.rb/issues/775) | The product lock Pact passes when a conflict becomes a server error | open |
| [#774](https://github.com/zerocracy/baza.rb/pull/774) | #773 Require a completed job in the finished check Pact | open |
| [#773](https://github.com/zerocracy/baza.rb/issues/773) | The finished job Pact also accepts an in-progress response | open |
| [#772](https://github.com/zerocracy/baza.rb/pull/772) | #771 Bound the Sinatra fixture startup wait and check its greeting | open |
| [#771](https://github.com/zerocracy/baza.rb/issues/771) | The Sinatra readiness loop can consume the entire durable test deadline | open |
| [#770](https://github.com/zerocracy/baza.rb/pull/770) | #769 Measure the local HTTP fixture bodies in bytes | open |
| [#769](https://github.com/zerocracy/baza.rb/issues/769) | The local HTTP fixture truncates multibyte responses | open |
| [#768](https://github.com/zerocracy/baza.rb/pull/768) | #767 Release the live test's durable lock after failures | open |
| [#767](https://github.com/zerocracy/baza.rb/issues/767) | A failed live durable round trip leaves its lock held | open |
| [#766](https://github.com/zerocracy/baza.rb/pull/766) | #765 Check HTTP timeout values when constructing the Baza client | open |
| [#765](https://github.com/zerocracy/baza.rb/issues/765) | Invalid HTTP timeouts are accepted until the client makes its first request | open |
| [#764](https://github.com/zerocracy/baza.rb/pull/764) | #763 Finish an unknown-length download when the final range confirms its size | open |
| [#763](https://github.com/zerocracy/baza.rb/issues/763) | A complete download with an initially unknown size fails at the final range request | open |
| [#762](https://github.com/zerocracy/baza.rb/pull/762) | #761 Keep the chunk recovery loop from replaying unrelated upload failures | open |
| [#761](https://github.com/zerocracy/baza.rb/issues/761) | A chunk hint can replay an unchunked push or restart exhausted HTTP retries | open |
| [#760](https://github.com/zerocracy/baza.rb/pull/760) | #759 Keep live polling within the test deadline and report elapsed time | open |
| [#759](https://github.com/zerocracy/baza.rb/issues/759) | The test deadline interrupts the live job poll before it can report which job is pending | open |
| [#758](https://github.com/zerocracy/baza.rb/pull/758) | #757 Require a body matcher for numeric Pact responses | open |
| [#757](https://github.com/zerocracy/baza.rb/issues/757) | A header matcher lets a hard-coded numeric response pass the Pact release check | open |
| [#756](https://github.com/zerocracy/baza.rb/pull/756) | #755 Check each upload chunk against the original file size | open |
| [#755](https://github.com/zerocracy/baza.rb/issues/755) | A durable upload can report success after the source is truncated in place | open |
| [#753](https://github.com/zerocracy/baza.rb/pull/753) | #752 Package runtime files when building Baza from a source archive | open |
| [#752](https://github.com/zerocracy/baza.rb/issues/752) | Building the gem from a release source tarball drops the Ruby client and the Pact | open |
| [#751](https://github.com/zerocracy/baza.rb/pull/751) | #750 Accept empty acknowledgements for successful Pact uploads | open |
| [#750](https://github.com/zerocracy/baza.rb/issues/750) | The upload Pacts reject empty acknowledgements accepted by the Ruby client | open |
| [#749](https://github.com/zerocracy/baza.rb/pull/749) | #748 Report completed durable saves from the upload size | open |
| [#748](https://github.com/zerocracy/baza.rb/issues/748) | durable_save raises after a successful upload if the local source has moved | open |
| [#747](https://github.com/zerocracy/baza.rb/pull/747) | #746 Match plain-text response media types case-insensitively | open |
| [#746](https://github.com/zerocracy/baza.rb/issues/746) | Provider verification rejects valid capitalization of the text/plain response media type | open |
| [#745](https://github.com/zerocracy/baza.rb/pull/745) | #744 Accept arbitrary file contents in durable upload Pacts | open |
| [#744](https://github.com/zerocracy/baza.rb/issues/744) | The durable upload Pact rejects recognizable file contents sent as application/octet-stream | open |
| [#743](https://github.com/zerocracy/baza.rb/pull/743) | #742 Require HTTP 200 for complete download Pact examples | open |
| [#742](https://github.com/zerocracy/baza.rb/issues/742) | Download Pacts accept success statuses rejected by the Ruby client | open |
| [#741](https://github.com/zerocracy/baza.rb/pull/741) | #740 Accept supported durable filenames and valve badges in lookup Pacts | open |
| [#740](https://github.com/zerocracy/baza.rb/issues/740) | Lookup Pacts reject supported durable filenames and valve badges | open |
| [#739](https://github.com/zerocracy/baza.rb/pull/739) | #737 Accept multiline and empty job output in provider Pacts | open |
| [#738](https://github.com/zerocracy/baza.rb/pull/738) | #736 Verify the configured product and durable in lookup Pacts | open |
| [#737](https://github.com/zerocracy/baza.rb/issues/737) | Job-output Pacts reject valid multiline and empty text responses | open |
| [#736](https://github.com/zerocracy/baza.rb/issues/736) | Lookup Pacts accept results that contradict the configured product and durable states | open |
| [#735](https://github.com/zerocracy/baza.rb/pull/735) | #734 Share the retry limit across HTTP and transport failures | open |
| [#734](https://github.com/zerocracy/baza.rb/issues/734) | Alternating HTTP failures and transport timeouts exceed the configured retry count | open |
| [#733](https://github.com/zerocracy/baza.rb/pull/733) | #732 Decode x-gzip durable downloads using the gzip decoder | open |
| [#732](https://github.com/zerocracy/baza.rb/issues/732) | Durable downloads write compressed bytes when the server uses the x-gzip content coding | open |
| [#731](https://github.com/zerocracy/baza.rb/pull/731) | #730 Accept supported numeric balance bodies in the provider Pact | open |
| [#730](https://github.com/zerocracy/baza.rb/issues/730) | The published balance Pact rejects numeric bodies accepted by the client | open |
| [#729](https://github.com/zerocracy/baza.rb/pull/729) | Download empty durables when the initial byte range is unsatisfiable | open |
| [#723](https://github.com/zerocracy/baza.rb/pull/723) | #722 Retry interrupted GET responses even after successful HTTP headers | open |
| [#722](https://github.com/zerocracy/baza.rb/issues/722) | A GET interrupted after HTTP 200 headers can return a truncated factbase as a success | closed |
| [#721](https://github.com/zerocracy/baza.rb/pull/721) | #720 Finalize the consumer Pact only when an interaction was requested | open |
| [#720](https://github.com/zerocracy/baza.rb/issues/720) | Filtering the test suite to an ordinary unit test fails if no Pact was generated | open |
| [#719](https://github.com/zerocracy/baza.rb/pull/719) | #718 Align the exit-code Pact with the client wire format | open |
| [#718](https://github.com/zerocracy/baza.rb/issues/718) | The consumer Pact rejects the signed exit codes accepted by the client | open |
| [#717](https://github.com/zerocracy/baza.rb/pull/717) | #716 Generate release Pacts with the tagged consumer version | open |
| [#716](https://github.com/zerocracy/baza.rb/issues/716) | The released Pact names the development version instead of its tagged consumer version | open |
| [#715](https://github.com/zerocracy/baza.rb/pull/715) | #714 Declare the libraries required by the shipped clients | open |
| [#714](https://github.com/zerocracy/baza.rb/issues/714) | The packaged clients require libraries that consumer bundles do not install | open |
| [#713](https://github.com/zerocracy/baza.rb/pull/713) | #712 Accept mixed-case GitHub logins in consumer Pacts | open |
| [#712](https://github.com/zerocracy/baza.rb/issues/712) | The released consumer Pact rejects valid mixed-case GitHub logins | open |
| [#711](https://github.com/zerocracy/baza.rb/pull/711) | Verify the actual cached value in the valve provider contract | open |
| [#710](https://github.com/zerocracy/baza.rb/pull/710) | Show how to read the latest job result with the Ruby client | open |
| [#709](https://github.com/zerocracy/baza.rb/pull/709) | Report source bytes and accepted requests after upload recovery | closed unmerged |
| [#708](https://github.com/zerocracy/baza.rb/pull/708) | Preserve decompressed job payload bytes under Ruby transcoding | open |
| [#707](https://github.com/zerocracy/baza.rb/pull/707) | Decode textual job output and verification reports | open |
| [#706](https://github.com/zerocracy/baza.rb/pull/706) | #705 Read HTTP balances as finite decimal numbers | open |
| [#705](https://github.com/zerocracy/baza.rb/issues/705) | Ruby numeric literal syntax in an HTTP balance is reported as an ordinary account balance | open |
| [#704](https://github.com/zerocracy/baza.rb/pull/704) | #703 Release the consumer Pact server after failed interactions | open |
| [#703](https://github.com/zerocracy/baza.rb/issues/703) | A mismatched consumer contract leaves its local Pact mock server listening | open |
| [#702](https://github.com/zerocracy/baza.rb/pull/702) | #701 Clean test reports only when running the test task | open |
| [#701](https://github.com/zerocracy/baza.rb/issues/701) | Listing Rake tasks deletes the previously generated consumer Pact | open |
| [#700](https://github.com/zerocracy/baza.rb/pull/700) | #699 Build the package manifest from the gem checkout | open |
| [#699](https://github.com/zerocracy/baza.rb/issues/699) | Loading the gemspec from a different checkout packages files from that checkout | open |
| [#679](https://github.com/zerocracy/baza.rb/pull/679) | #676 Reject metadata entries that the push header cannot represent | open |
| [#678](https://github.com/zerocracy/baza.rb/pull/678) | #675 Continue immediately when a ranged download received data | open |
| [#677](https://github.com/zerocracy/baza.rb/pull/677) | #672 Return the server job ID from push | open |
| [#676](https://github.com/zerocracy/baza.rb/issues/676) | push serializes an empty metadata item identically to an empty metadata list | open |
| [#675](https://github.com/zerocracy/baza.rb/issues/675) | Durable downloads pause after every streamed range without Content-Length | open |
| [#672](https://github.com/zerocracy/baza.rb/issues/672) | BazaRb#push discards the JobId returned by the server | open |
| [#671](https://github.com/zerocracy/baza.rb/issues/671) | The consumer Pact cannot serve a binary factbase response containing NUL bytes | open |
| [#670](https://github.com/zerocracy/baza.rb/issues/670) | Chunked durable uploads mix file versions after an atomic replacement of the source path | open |
| [#664](https://github.com/zerocracy/baza.rb/issues/664) | The client tests accept a constant successful result from verified for every job | open |
| [#661](https://github.com/zerocracy/baza.rb/issues/661) | The released Pact loses all field matchers for URL-encoded forms | open |
| [#660](https://github.com/zerocracy/baza.rb/issues/660) | The released Pact rejects product names containing hyphens | open |
| [#658](https://github.com/zerocracy/baza.rb/issues/658) | The upload tests accept a chunk header on a payload that exactly fits one request | open |
| [#656](https://github.com/zerocracy/baza.rb/pull/656) | Cover an empty cached valve result | **merged** |
| [#655](https://github.com/zerocracy/baza.rb/issues/655) | durable_load combines byte ranges from different versions of the same file | open |
| [#654](https://github.com/zerocracy/baza.rb/issues/654) | Cover an empty cached valve result without invoking the computation | closed |
| [#652](https://github.com/zerocracy/baza.rb/pull/652) | #651: Count stdout lines without splitting the response | **merged** |
| [#651](https://github.com/zerocracy/baza.rb/issues/651) | Job stdout diagnostics lose trailing blank lines and allocate an array as large as the log | closed |
| [#649](https://github.com/zerocracy/baza.rb/issues/649) | Downloading large HTTP responses repeatedly copies the entire prefix | open |
| [#642](https://github.com/zerocracy/baza.rb/pull/642) | #639 Honor longer Retry-After cooldowns for transient responses | **merged** |
| [#640](https://github.com/zerocracy/baza.rb/pull/640) | #637 Request identity encoding for downloads when compression is disabled | **merged** |
| [#639](https://github.com/zerocracy/baza.rb/issues/639) | HTTP retries ignore the server's Retry-After cooldown | closed |
| [#638](https://github.com/zerocracy/baza.rb/issues/638) | Chunk recovery rejects the valid terminator after the server has accepted the last data chunk | open |
| [#637](https://github.com/zerocracy/baza.rb/issues/637) | Downloads still advertise gzip when the client is configured with compress: false | closed |
| [#606](https://github.com/zerocracy/baza.rb/pull/606) | Reject fake payments below the supported decimal precision | **merged** |
| [#605](https://github.com/zerocracy/baza.rb/pull/605) | Reject upload hints that skip unattempted chunks | **merged** |
| [#604](https://github.com/zerocracy/baza.rb/pull/604) | Validate upload chunk sizes in the fake client | **merged** |
| [#603](https://github.com/zerocracy/baza.rb/pull/603) | Create parent directories for fake durable downloads | **merged** |
| [#582](https://github.com/zerocracy/baza.rb/pull/582) | Replace partial downloads when the server returns a complete response | **merged** |
| [#581](https://github.com/zerocracy/baza.rb/pull/581) | Truncate payment amounts consistently before sending them | **merged** |
| [#580](https://github.com/zerocracy/baza.rb/pull/580) | Validate durable placement response identifiers | **merged** |
| [#579](https://github.com/zerocracy/baza.rb/pull/579) | Reject malformed recent job IDs and exit-code responses | **merged** |

## Chain-Love/chain-love

| | Title | State |
| --- | --- | --- |
| [#9582](https://github.com/Chain-Love/chain-love/pull/9582) | Record the Axelar GMP tracking guide submission | open |
| [#9581](https://github.com/Chain-Love/chain-love/pull/9581) | Record the AVAIL VectorX network guide submission | open |
| [#9580](https://github.com/Chain-Love/chain-love/pull/9580) | Record the tonutils-go wallet documentation submission | open |
| [#9579](https://github.com/Chain-Love/chain-love/pull/9579) | Record the Chain.Love llms.txt Hub submission | open |
| [#9577](https://github.com/Chain-Love/chain-love/pull/9577) | Track the Korean network API directory submission | open |
| [#9576](https://github.com/Chain-Love/chain-love/pull/9576) | Record the outcome of the MCP Go documentation request | open |
| [#7856](https://github.com/Chain-Love/chain-love/pull/7856) | data(storages): add Tarlo Starter and Pro IPFS pinning plans | **merged** |
| [#7855](https://github.com/Chain-Love/chain-love/pull/7855) | data(avalanche): list AvalancheGo stores for EVM state, transfers, UTXOs and accepted containers | **merged** |
| [#7854](https://github.com/Chain-Love/chain-love/pull/7854) | data(filecoin): document where Forest, Boost, F3 and Lotus store node data | **merged** |
| [#7724](https://github.com/Chain-Love/chain-love/pull/7724) | Record the public-apis-cn outreach as rejected | **merged** |
| [#7723](https://github.com/Chain-Love/chain-love/pull/7723) | Record the awesome-LLM-resources outreach as rejected | **merged** |
| [#7722](https://github.com/Chain-Love/chain-love/pull/7722) | Record the electrs outreach as rejected | **merged** |
| [#7721](https://github.com/Chain-Love/chain-love/pull/7721) | Track the MCP Go client documentation issue in the outreach registry | **merged** |
| [#7720](https://github.com/Chain-Love/chain-love/pull/7720) | Record Sui faucet guidance in the outreach registry | **merged** |
| [#7719](https://github.com/Chain-Love/chain-love/pull/7719) | Remove the outdated row number from the Collabnix outreach note | **merged** |
| [#6863](https://github.com/Chain-Love/chain-love/pull/6863) | fix(ci): keep link reports when LinkedIn returns HTTP 999 | open |
| [#6666](https://github.com/Chain-Love/chain-love/pull/6666) | data(reya): document Stork price feeds through Reya oracle adapters | open |
| [#6665](https://github.com/Chain-Love/chain-love/pull/6665) | data(avalanche): document Uniswap v2 and v3 pool oracles | open |
| [#6664](https://github.com/Chain-Love/chain-love/pull/6664) | data(storages): add Octopin IPFS plans and its NFT checker on Avalanche | open |
| [#6507](https://github.com/Chain-Love/chain-love/pull/6507) | Link the Rootstock listing request and refresh the Public APIs registry note | **merged** |
| [#6505](https://github.com/Chain-Love/chain-love/pull/6505) | Add the outreach registry row for iamismile/web-dev-resources | **merged** |
| [#6503](https://github.com/Chain-Love/chain-love/pull/6503) | Add the outreach registry row for ai-for-developers/awesome-ai-coding-tools | **merged** |
| [#6201](https://github.com/Chain-Love/chain-love/pull/6201) | Add the outreach registry row for davila7/claude-code-templates | **merged** |
| [#6196](https://github.com/Chain-Love/chain-love/pull/6196) | Add the outreach registry row for bkrem/awesome-solidity | **merged** |
| [#5934](https://github.com/Chain-Love/chain-love/pull/5934) | Add the outreach registry rows for collabnix/awesome-mcp-lists and sylviangth/awesome-remote-mcp-servers | **merged** |
| [#5871](https://github.com/Chain-Love/chain-love/pull/5871) | data(sdks): list RainbowKit for Filecoin EVM and Fuse | **merged** |
| [#5870](https://github.com/Chain-Love/chain-love/pull/5870) | data(sdks): add Safe-eth-py for Filecoin and Fuse | **merged** |
| [#5569](https://github.com/Chain-Love/chain-love/pull/5569) | data(sui): correct Nodit's Sui rows to gRPC and drop the archive rows | **merged** |
| [#5428](https://github.com/Chain-Love/chain-love/pull/5428) | data(storages): remove Tableland, now redirecting to the Recall Labs wind-down notice | **merged** |
| [#5420](https://github.com/Chain-Love/chain-love/pull/5420) | data(security): add Quantstamp Penetration Testing for all-networks | **merged** |
| [#5419](https://github.com/Chain-Love/chain-love/pull/5419) | data(services): consolidate Fireblocks Wallets-as-a-Service in one global listing | **merged** |
| [#5402](https://github.com/Chain-Love/chain-love/pull/5402) | Add outreach registry rows for public-apis and marcelscruz | **merged** |
| [#5359](https://github.com/Chain-Love/chain-love/pull/5359) | Mark VoltAgent/official-mcp-servers#81 as rejected in the outreach registry | **merged** |
| [#5351](https://github.com/Chain-Love/chain-love/pull/5351) | feat(validate-csv): check the link format in providers.csv | **merged** |
| [#5350](https://github.com/Chain-Love/chain-love/pull/5350) | feat(validate-csv): require uppercase TRUE/FALSE in boolean columns | **merged** |
| [#5286](https://github.com/Chain-Love/chain-love/pull/5286) | Mark yjjnls/awesome-blockchain#162 as merged in the outreach registry | **merged** |
| [#5273](https://github.com/Chain-Love/chain-love/pull/5273) | data(services): correct AlgoKit LocalNet access to Public | **merged** |
| [#5146](https://github.com/Chain-Love/chain-love/pull/5146) | Add outreach registry rows for VoltAgent, Sagargupta16, yjjnls and AlexMili | **merged** |
| [#5128](https://github.com/Chain-Love/chain-love/pull/5128) | feat(validate): limit actionButtons to two per row | **merged** |
| [#5116](https://github.com/Chain-Love/chain-love/pull/5116) | docs: add a before-you-submit checklist to AGENTS.md and CONTRIBUTING.md | **merged** |
| [#5068](https://github.com/Chain-Love/chain-love/pull/5068) | Mark the Optimism outreach PR as rejected in the registry | **merged** |
| [#5063](https://github.com/Chain-Love/chain-love/pull/5063) | data(analytics): add CoinMarketCap Keyless Public API for Filecoin | **merged** |
| [#5046](https://github.com/Chain-Love/chain-love/pull/5046) | assets: add missing Sprintcheckout provider logo | **merged** |
| [#4948](https://github.com/Chain-Love/chain-love/pull/4948) | Add the registry row for the Rootstock outreach PR | **merged** |
| [#4764](https://github.com/Chain-Love/chain-love/pull/4764) | data(ramps): add Bitnovo Ramp on Avalanche | **merged** |
| [#4750](https://github.com/Chain-Love/chain-love/pull/4750) | data(optimism): correct availableApis and inherited values on the GetBlock and NOWNodes rows | **merged** |
| [#4633](https://github.com/Chain-Love/chain-love/pull/4633) | data(rootstock): correct availableApis on the GetBlock and NOWNodes free plans | **merged** |
| [#4487](https://github.com/Chain-Love/chain-love/pull/4487) | Mark the toolsdk-ai outreach PR as merged in the registry | **merged** |
| [#4485](https://github.com/Chain-Love/chain-love/pull/4485) | Add registry rows for the mcpHQ and Optimism outreach PRs | **merged** |
| [#4435](https://github.com/Chain-Love/chain-love/pull/4435) | Add registry rows for Harun's handed-over outreach and toolsdk-ai | **merged** |
| [#4379](https://github.com/Chain-Love/chain-love/pull/4379) | fix(ci): remove the deleted enrich_verified_metrics.py from the JSON release workflow | **merged** |
| [#4286](https://github.com/Chain-Love/chain-love/pull/4286) | data(providers): fill 14 missing social, docs and support-email fields for 13 providers | **merged** |
| [#4282](https://github.com/Chain-Love/chain-love/pull/4282) | data(security): add iosiro smart contract audits, penetration testing and threat modeling | **merged** |
| [#4225](https://github.com/Chain-Love/chain-love/pull/4225) | data(analytics): add Coinranking API offers (Free, Startup, Professional, Enterprise), listed on Filecoin, Algorand and Somnia | **merged** |
| [#3980](https://github.com/Chain-Love/chain-love/issues/3980) | Ramp Network is listed on Algorand and Mercuryo on Filecoin, but neither sells that network's asset | closed |
| [#3979](https://github.com/Chain-Love/chain-love/issues/3979) | [DBIP] explorers mixes eight kinds of product with no field to tell them apart: 120 of 410 listings are not block explorers | open |
| [#3978](https://github.com/Chain-Love/chain-love/pull/3978) | data(faucets): remove the LearnWeb3 faucet, suspended since August | **merged** |
| [#3858](https://github.com/Chain-Love/chain-love/pull/3858) | data(algorand): add Folks Finance TestNet faucet | **merged** |
| [#3857](https://github.com/Chain-Love/chain-love/pull/3857) | data(filecoin): list RedStone FIL/USD push feeds on mainnet and Calibration | **merged** |
| [#3856](https://github.com/Chain-Love/chain-love/pull/3856) | data(explorers): remove tokenterminal-explorer, already listed under analytics | **merged** |
| [#3852](https://github.com/Chain-Love/chain-love/issues/3852) | 18 provider rows carry a Discord invite that no longer resolves | open |
| [#3851](https://github.com/Chain-Love/chain-love/pull/3851) | fix(hooks): look for the venv interpreter where Windows puts it | **merged** |
| [#3850](https://github.com/Chain-Love/chain-love/pull/3850) | data(providers): repair two dead Discord invites and normalise eleven link values | **merged** |
| [#3577](https://github.com/Chain-Love/chain-love/pull/3577) | data(providers): fill 6 missing github organisations, matched by website domain (batch 1 of 1) | **merged** |
| [#3574](https://github.com/Chain-Love/chain-love/issues/3574) | [DBIP] Seven columns are reserved for the team's automation and hold 0–13% real data; run the scripts, open the fields, or drop the columns | open |
| [#3557](https://github.com/Chain-Love/chain-love/issues/3557) | [DBIP] `TBD` acts as a missing-value sentinel in 685 cells across five categories; the Style Guide reserves it for internal use and three wiki examples teach it anyway | open |
| [#3347](https://github.com/Chain-Love/chain-love/issues/3347) | [DBIP] The link check cannot validate the x and linkedin columns: 60% of its errors are X and LinkedIn refusing CI, not broken links | open |
| [#3326](https://github.com/Chain-Love/chain-love/pull/3326) | data(providers): fill 8 missing link cells for 6 providers and clear one dead docs link | **merged** |
| [#3325](https://github.com/Chain-Love/chain-love/pull/3325) | data(providers): fill 16 missing link cells for 16 providers (batch 3 of 4) | **merged** |
| [#3324](https://github.com/Chain-Love/chain-love/pull/3324) | data(providers): fill 12 missing link cells for 11 providers (batch 2 of 4) | **merged** |
| [#3323](https://github.com/Chain-Love/chain-love/pull/3323) | data(providers): fill 32 missing link cells for 23 providers (batch 1 of 4) | **merged** |
| [#3322](https://github.com/Chain-Love/chain-love/issues/3322) | [DBIP] 154 of 720 providers name a logoPath file that does not exist, and nothing validates it | closed |
| [#3304](https://github.com/Chain-Love/chain-love/issues/3304) | [DBIP] The converter warns six times that three networks lose all their all-networks apis and analytics offers, then exits 0 | open |
| [#3303](https://github.com/Chain-Love/chain-love/issues/3303) | [DBIP] Clean 36 genuine duplicate JSON-list cells; preserve two positional QuickNode values | closed |
| [#3302](https://github.com/Chain-Love/chain-love/issues/3302) | [DBIP] `historicalData` holds a word from the row's own slug in 20 rows, and the same file shows where that concept belongs | open |
| [#3301](https://github.com/Chain-Love/chain-love/issues/3301) | [DBIP] References-Syntax says writing `null` prevents inheritance; the converter treats it exactly like a blank | closed |
| [#3300](https://github.com/Chain-Love/chain-love/issues/3300) | [DBIP] Six category pages teach a `chain` column that does not exist in the offer masters, shifting every field after it | closed |
| [#3299](https://github.com/Chain-Love/chain-love/issues/3299) | [DBIP] `tag` is defined on only 6 of the 14 category pages — the other 8 carry the column and 7 tagged offers out of 804 | closed |
| [#3293](https://github.com/Chain-Love/chain-love/issues/3293) | [DBIP] References-Syntax states that writing `null` blocks inheritance; running csv_to_json.py shows it inherits exactly like a blank, and the same paragraph says "provider" three times where it means "offer" | open |
| [#3292](https://github.com/Chain-Love/chain-love/issues/3292) | [DBIP] `tag` is defined on only 6 of the 14 category pages — the other 8 carry the column and 4 tagged offers out of 802 | closed |
| [#3291](https://github.com/Chain-Love/chain-love/issues/3291) | [DBIP] The worked example on 13 of 14 category pages is shifted one column: 12 share a single cause, and SDKs currently teaches `starred = TBD` | closed |
| [#3254](https://github.com/Chain-Love/chain-love/issues/3254) | [DBIP] Storage columns for `storages` (answering RFDBIP #433): it is the only category besides `services` with no columns of its own, and `toolType` reads `Storage` in all 41 rows | open |
| [#3240](https://github.com/Chain-Love/chain-love/issues/3240) | [DBIP] `planType` asks contributors to open a DBIP before adding a value; 13 arrived without one, and the undocumented spelling of `Pay-As-You-Go` now outnumbers the documented one 51 to 16 | open |
| [#3239](https://github.com/Chain-Love/chain-love/issues/3239) | [DBIP] The classification guide defines 13 of 14 categories; the missing one is `services`, which Services.md calls the purgatory the guide is supposed to route t | closed |
| [#3234](https://github.com/Chain-Love/chain-love/issues/3234) | [DBIP] `offer` is documented Blank: No but is empty in 1,228 of 1,460 canonical rows, leaving 138 providers with several unnamed offers | closed |
| [#3212](https://github.com/Chain-Love/chain-love/issues/3212) | [DBIP] #584 was closed as completed in February; none of its four changes are in the tree | closed |
| [#3156](https://github.com/Chain-Love/chain-love/issues/3156) | [DBIP] oracles and ramps are the only categories with no price column at all | closed |
| [#3152](https://github.com/Chain-Love/chain-love/pull/3152) | data(filecoin): add Forest Explorer USDFC faucet | **merged** |
| [#3136](https://github.com/Chain-Love/chain-love/pull/3136) | data(providers): fill 14 verified contact and social fields on 12 providers | **merged** |
| [#2995](https://github.com/Chain-Love/chain-love/pull/2995) | data(solana): correct `technology` on 18 rows that declare EVM on a non-EVM chain | **merged** |
| [#2685](https://github.com/Chain-Love/chain-love/issues/2685) | [DBIP] starred sits after pricing in 6 explorers.csv listings and after additionalFeatures in the master and the other 72 | closed |
| [#2684](https://github.com/Chain-Love/chain-love/issues/2684) | [DBIP] 36 of 42 services.csv network listings order planName before planType, against the master and the byte-identical storages schema | closed |
| [#2683](https://github.com/Chain-Love/chain-love/issues/2683) | [DBIP] Normalize literal NULL/null sentinels in APIs, bridges and faucets | open |
| [#2682](https://github.com/Chain-Love/chain-love/issues/2682) | [DBIP] wallets names its audit column `audit`; the three other audit-carrying categories name it `auditsPerformed` | open |
| [#2681](https://github.com/Chain-Love/chain-love/issues/2681) | [DBIP] economicalSecurity/economicalSecurityNote misspell "economic security" in all 219 bridge and oracle files | open |
| [#2554](https://github.com/Chain-Love/chain-love/issues/2554) | [DBIP] toolType is used as a closed vocabulary but never documented as one - 119 of 126 services cells sit outside its examples | open |
| [#2553](https://github.com/Chain-Love/chain-love/issues/2553) | [Documentation] planType is a closed vocabulary that is missing the value #233 approved, and 93 cells sit outside it | closed |
| [#2551](https://github.com/Chain-Love/chain-love/issues/2551) | [DBIP] The six columns #584 decided to remove are all still in the database, five months on | open |
| [#2550](https://github.com/Chain-Love/chain-love/issues/2550) | [Documentation] providers.csv is the root table of the model and the only one with no Column Definitions page | open |
| [#2482](https://github.com/Chain-Love/chain-love/issues/2482) | [Documentation] The schema.json published in the wiki is 6 definitions and 22 columns behind the one the CI validates against | closed |
| [#2481](https://github.com/Chain-Love/chain-love/issues/2481) | [DBIP] explorers is the only category that names the common price column `pricing` | open |
| [#2480](https://github.com/Chain-Love/chain-love/issues/2480) | [DBIP] Three columns documented as never-blank are missing entirely from up to 9 of the 14 categories | closed |
| [#2460](https://github.com/Chain-Love/chain-love/issues/2460) | [DBIP] The `github` column holds two different kinds of value | closed |
| [#2458](https://github.com/Chain-Love/chain-love/pull/2458) | Add 9 missing provider logos; fix lunarcrush filename case | **merged** |
| [#2453](https://github.com/Chain-Love/chain-love/pull/2453) | Add Sia and Walrus decentralized storage networks | **merged** |
| [#2452](https://github.com/Chain-Love/chain-love/pull/2452) | Add Code4rena, Sherlock and Immunefi audit platforms | **merged** |
| [#2451](https://github.com/Chain-Love/chain-love/pull/2451) | Add Certora and Dedaub formal-verification and analysis tooling | **merged** |
| [#2448](https://github.com/Chain-Love/chain-love/pull/2448) | Remove ERCx: product discontinued, domain no longer resolves | **merged** |
| [#2446](https://github.com/Chain-Love/chain-love/pull/2446) | Update six offer URLs that permanently moved | **merged** |
| [#2445](https://github.com/Chain-Love/chain-love/pull/2445) | Remove Martian Wallet: every domain is dead or repointed elsewhere | **merged** |
| [#2444](https://github.com/Chain-Love/chain-love/pull/2444) | Update five provider URLs that permanently moved | **merged** |
| [#2443](https://github.com/Chain-Love/chain-love/pull/2443) | Remove Dapp Pocket: domain lapsed and now redirects to unrelated content | **merged** |
| [#1989](https://github.com/Chain-Love/chain-love/pull/1989) | Fix OMNIA website links | **merged** |
| [#1988](https://github.com/Chain-Love/chain-love/pull/1988) | Remove sunset Blocknative API listings | **merged** |
| [#1987](https://github.com/Chain-Love/chain-love/pull/1987) | Fix Altitude links | **merged** |
| [#1986](https://github.com/Chain-Love/chain-love/pull/1986) | Fix Umbria bridge links | **merged** |
| [#1985](https://github.com/Chain-Love/chain-love/pull/1985) | Fix Gate Web3 wallet links | **merged** |
| [#1984](https://github.com/Chain-Love/chain-love/pull/1984) | Fix Uniblock JSON-RPC docs links | **merged** |
| [#1983](https://github.com/Chain-Love/chain-love/pull/1983) | Update Chainbase Chain RPC links | **merged** |
| [#1982](https://github.com/Chain-Love/chain-love/pull/1982) | Remove unavailable Cookbook MCP listing | **merged** |
| [#1981](https://github.com/Chain-Love/chain-love/pull/1981) | Remove unsupported Banxa MCP listing | **merged** |
| [#1979](https://github.com/Chain-Love/chain-love/pull/1979) | Fix LlamaNodes premium links | **merged** |
| [#1978](https://github.com/Chain-Love/chain-love/pull/1978) | Remove decommissioned Hashport bridge listings | **merged** |
| [#1977](https://github.com/Chain-Love/chain-love/pull/1977) | Fix GeroWallet GitHub link | **merged** |
| [#1976](https://github.com/Chain-Love/chain-love/pull/1976) | Replace Crypto APIs referral links | **merged** |
| [#1975](https://github.com/Chain-Love/chain-love/pull/1975) | Fix Tenderly canonical documentation links | **merged** |
| [#1866](https://github.com/Chain-Love/chain-love/pull/1866) | Fix stale Meld, Moralis, and LunarCrush links | **merged** |

## zerocracy/zerocracy-mcp-server

| | Title | State |
| --- | --- | --- |
| [#322](https://github.com/zerocracy/zerocracy-mcp-server/pull/322) | #321: Check the product name that Baza receives when a query value contains delimiters | open |
| [#321](https://github.com/zerocracy/zerocracy-mcp-server/issues/321) | Baza client tests miss collisions between product names such as Ops+A and Ops A | open |
| [#320](https://github.com/zerocracy/zerocracy-mcp-server/pull/320) | #319: Check the JSON types of advice arguments before a Baza call | open |
| [#319](https://github.com/zerocracy/zerocracy-mcp-server/issues/319) | The advice tests let null arguments become text in Baza requests | open |
| [#318](https://github.com/zerocracy/zerocracy-mcp-server/pull/318) | #317: Distinguish a complete Baza reply from partial content and queued work | open |
| [#317](https://github.com/zerocracy/zerocracy-mcp-server/issues/317) | The Baza tests accept a 206 catalog fragment and a 202 queue notice as finished results | open |
| [#316](https://github.com/zerocracy/zerocracy-mcp-server/pull/316) | #315: Check catalog and advice paths under a Baza deployment prefix | open |
| [#315](https://github.com/zerocracy/zerocracy-mcp-server/issues/315) | The Baza client tests cannot detect the loss of a deployment path prefix | open |
| [#314](https://github.com/zerocracy/zerocracy-mcp-server/pull/314) | #313: Distinguish failed advice requests from successful replies over MCP | open |
| [#313](https://github.com/zerocracy/zerocracy-mcp-server/issues/313) | The advice tests accept a provider failure as successful advice | open |
| [#312](https://github.com/zerocracy/zerocracy-mcp-server/pull/312) | #311: Check the resources/list error response and the next successful lookup | open |
| [#311](https://github.com/zerocracy/zerocracy-mcp-server/issues/311) | Tests for resources/list cannot distinguish a failed catalog lookup from an empty catalog | open |
| [#310](https://github.com/zerocracy/zerocracy-mcp-server/pull/310) | #309: Check that the productivity prompt requires a product in discovery and execution | open |
| [#309](https://github.com/zerocracy/zerocracy-mcp-server/issues/309) | The prompt tests accept an optional product even though the prompt requires one | open |
| [#306](https://github.com/zerocracy/zerocracy-mcp-server/pull/306) | #305 Apply the packed startup deadline through the first tools/list response | open |
| [#305](https://github.com/zerocracy/zerocracy-mcp-server/issues/305) | The packed startup test passes when tools/list takes over ten seconds | open |
| [#304](https://github.com/zerocracy/zerocracy-mcp-server/pull/304) | #303 Report a blank Zerocracy token before calling Baza | open |
| [#303](https://github.com/zerocracy/zerocracy-mcp-server/issues/303) | A whitespace-only ZEROCRACY_TOKEN sends an empty header to Baza | open |
| [#300](https://github.com/zerocracy/zerocracy-mcp-server/pull/300) | #299 Check the Baza resource selector on the HTTP side of a product read | open |
| [#299](https://github.com/zerocracy/zerocracy-mcp-server/issues/299) | The product read tests pass when the HTTP request loses name=product | open |
| [#298](https://github.com/zerocracy/zerocracy-mcp-server/pull/298) | #297 Use a readable subject for an unnamed product in the productivity prompt | open |
| [#297](https://github.com/zerocracy/zerocracy-mcp-server/issues/297) | The productivity prompt shows empty quotation marks for a blank product | open |
| [#293](https://github.com/zerocracy/zerocracy-mcp-server/pull/293) | #292 Run the Rultor build on Node 24 | open |
| [#292](https://github.com/zerocracy/zerocracy-mcp-server/issues/292) | Rultor installs Node 18 and stops at the Jest configuration during merges | open |
| [#290](https://github.com/zerocracy/zerocracy-mcp-server/pull/290) | #289 Check the token received by FakeBaza on consecutive GET and PUT requests | open |
| [#289](https://github.com/zerocracy/zerocracy-mcp-server/issues/289) | Baza tests pass even if the client omits the Zerocracy token on every request | open |
| [#284](https://github.com/zerocracy/zerocracy-mcp-server/pull/284) | #283 Preserve the distinction between damaged and valid UTF-8 in product names | open |
| [#283](https://github.com/zerocracy/zerocracy-mcp-server/issues/283) | Two different product records become the same resource when a UTF-8 sequence is truncated | open |
| [#282](https://github.com/zerocracy/zerocracy-mcp-server/pull/282) | #281 Identify Baza requests whose response body fails to load | open |
| [#281](https://github.com/zerocracy/zerocracy-mcp-server/issues/281) | An unreadable HTTP 200 response loses the Baza request context | open |
| [#276](https://github.com/zerocracy/zerocracy-mcp-server/pull/276) | #275 Run the installed Windows launcher in the package test | open |
| [#275](https://github.com/zerocracy/zerocracy-mcp-server/issues/275) | The Windows package check passes when npm installs no executable | open |
| [#274](https://github.com/zerocracy/zerocracy-mcp-server/pull/274) | #273 Bound CLI shutdown after the MCP client closes stdin | open |
| [#273](https://github.com/zerocracy/zerocracy-mcp-server/issues/273) | The CLI stays alive after stdin closes while Baza is sending the product list | open |
| [#272](https://github.com/zerocracy/zerocracy-mcp-server/pull/272) | #271 Preserve Baza flash messages and failure marks in HTTP errors | open |
| [#271](https://github.com/zerocracy/zerocracy-mcp-server/issues/271) | Baza's explanation and failure mark can disappear from MCP tool errors | open |
| [#270](https://github.com/zerocracy/zerocracy-mcp-server/pull/270) | #269 Expose the advice tool's nonblank requirement in its JSON Schema | open |
| [#269](https://github.com/zerocracy/zerocracy-mcp-server/issues/269) | The schema in tools/list approves advice arguments that tools/call rejects | open |
| [#267](https://github.com/zerocracy/zerocracy-mcp-server/pull/267) | #266 Check the installed CLI's tool, prompt and resource template | open |
| [#266](https://github.com/zerocracy/zerocracy-mcp-server/issues/266) | The installed package check still passes if the entry point stops loading prompts or resources | open |
| [#265](https://github.com/zerocracy/zerocracy-mcp-server/pull/265) | #264 Propagate HTTP listener failures from FakeBaza startup | open |
| [#264](https://github.com/zerocracy/zerocracy-mcp-server/issues/264) | FakeBaza startup leaves the test waiting after the HTTP listener reports a bind error | open |
| [#263](https://github.com/zerocracy/zerocracy-mcp-server/pull/263) | #262 Match MCP test responses by JSON-RPC request ID | open |
| [#262](https://github.com/zerocracy/zerocracy-mcp-server/issues/262) | The once helper can return a resource notification instead of the requested list | open |
| [#261](https://github.com/zerocracy/zerocracy-mcp-server/pull/261) | #260 Report missing product resources with their MCP error code and URI | open |
| [#260](https://github.com/zerocracy/zerocracy-mcp-server/issues/260) | Reading a missing product returns an internal error instead of the MCP resource error | open |
| [#257](https://github.com/zerocracy/zerocracy-mcp-server/pull/257) | #256 Serialize overlapping exchanges in the MCP test helper | open |
| [#256](https://github.com/zerocracy/zerocracy-mcp-server/issues/256) | Concurrent calls to the once helper can lose the first MCP response | open |
| [#255](https://github.com/zerocracy/zerocracy-mcp-server/pull/255) | #254 Reject HTML pages returned by the product catalog | open |
| [#254](https://github.com/zerocracy/zerocracy-mcp-server/issues/254) | An HTML maintenance page becomes a list of product resources | open |
| [#253](https://github.com/zerocracy/zerocracy-mcp-server/pull/253) | #252 Report blank management advice as a tool error | open |
| [#252](https://github.com/zerocracy/zerocracy-mcp-server/issues/252) | Blank Baza advice is reported as a successful tool result | open |
| [#251](https://github.com/zerocracy/zerocracy-mcp-server/pull/251) | #250 Disconnect the test transport before reporting a response timeout | open |
| [#250](https://github.com/zerocracy/zerocracy-mcp-server/issues/250) | The once test helper leaves the server connected after a response timeout | open |
| [#249](https://github.com/zerocracy/zerocracy-mcp-server/pull/249) | #248 Use the server’s own tsconfig when launching the local CLI | open |
| [#248](https://github.com/zerocracy/zerocracy-mcp-server/issues/248) | Launching cli.cjs from a TypeScript project can load the caller’s path aliases instead of the server’s dependencies | open |
| [#247](https://github.com/zerocracy/zerocracy-mcp-server/pull/247) | #246 Reject a Baza base URL that would hide the requested endpoint | open |
| [#246](https://github.com/zerocracy/zerocracy-mcp-server/issues/246) | A query or fragment in ZEROCRACY_HOST can turn an unrelated HTTP response into the product list | open |
| [#242](https://github.com/zerocracy/zerocracy-mcp-server/pull/242) | #241 Verify the advice body through an MCP client and HTTP provider | open |
| [#241](https://github.com/zerocracy/zerocracy-mcp-server/issues/241) | The HTTP adapter tests stay green when the management concern is dropped from the PUT body | open |
| [#240](https://github.com/zerocracy/zerocracy-mcp-server/pull/240) | #239 Document jq for the MCP Inspector integration test | open |
| [#239](https://github.com/zerocracy/zerocracy-mcp-server/issues/239) | The documented contributor build fails at the Inspector check when jq is missing | open |
| [#238](https://github.com/zerocracy/zerocracy-mcp-server/pull/238) | #237 Declare the Node.js runtime required by the installed MCP server | open |
| [#237](https://github.com/zerocracy/zerocracy-mcp-server/issues/237) | Fresh production installs reject Node 18 despite the package runtime declaration | open |
| [#236](https://github.com/zerocracy/zerocracy-mcp-server/pull/236) | #235 Document Git in the Claude Desktop installation prerequisites | open |
| [#235](https://github.com/zerocracy/zerocracy-mcp-server/issues/235) | Claude Desktop setup omits Git, which npx uses to fetch the configured server | open |
| [#234](https://github.com/zerocracy/zerocracy-mcp-server/pull/234) | #233 Resolve npm from PATH in the Windows package check | open |
| [#233](https://github.com/zerocracy/zerocracy-mcp-server/issues/233) | The Windows package check assumes npm is installed beside node.exe | open |
| [#232](https://github.com/zerocracy/zerocracy-mcp-server/pull/232) | Release the Baza response stream after reporting an HTTP error | open |
| [#230](https://github.com/zerocracy/zerocracy-mcp-server/pull/230) | Isolate the MCP Inspector response for each integration run | open |
| [#228](https://github.com/zerocracy/zerocracy-mcp-server/pull/228) | #227 Report the installed release version in the MCP handshake | open |
| [#227](https://github.com/zerocracy/zerocracy-mcp-server/issues/227) | MCP initialization reports version 0.0.0 even for a release-stamped package | open |
| [#223](https://github.com/zerocracy/zerocracy-mcp-server/pull/223) | #222 Run the complete recommended TypeScript ESLint preset | open |
| [#222](https://github.com/zerocracy/zerocracy-mcp-server/issues/222) | The lint config loads only the first entry of the recommended TypeScript preset | open |
| [#221](https://github.com/zerocracy/zerocracy-mcp-server/pull/221) | Complete product names in the productivity prompt and resource template | open |
| [#220](https://github.com/zerocracy/zerocracy-mcp-server/pull/220) | Show how to select a Zerocracy product for management advice | open |
| [#219](https://github.com/zerocracy/zerocracy-mcp-server/pull/219) | Exercise the management advice handler with a valid tools/call request | open |
| [#218](https://github.com/zerocracy/zerocracy-mcp-server/pull/218) | #217 Keep local build output out of the npm tarball | **merged** |
| [#217](https://github.com/zerocracy/zerocracy-mcp-server/issues/217) | The npm package includes generated coverage and build output | closed |
| [#216](https://github.com/zerocracy/zerocracy-mcp-server/pull/216) | #214 Require the advertised management advice tool in the inspector check | **merged** |
| [#215](https://github.com/zerocracy/zerocracy-mcp-server/pull/215) | #213 Launch the inspector fixture with Node on Windows and Unix | **merged** |
| [#214](https://github.com/zerocracy/zerocracy-mcp-server/issues/214) | The integration test passes when the Inspector lists no management advice tool | closed |
| [#213](https://github.com/zerocracy/zerocracy-mcp-server/issues/213) | The integration fixture cannot launch the server through stdio on Windows | closed |
| [#212](https://github.com/zerocracy/zerocracy-mcp-server/pull/212) | #211 Point setup instructions to the Claude Desktop configuration file | **merged** |
| [#211](https://github.com/zerocracy/zerocracy-mcp-server/issues/211) | Setup instructions name a different file from Claude Desktop’s MCP configuration | closed |
| [#210](https://github.com/zerocracy/zerocracy-mcp-server/pull/210) | #209 Set the release version without changing dependency ranges | **merged** |
| [#209](https://github.com/zerocracy/zerocracy-mcp-server/issues/209) | Stamping a release tag also rewrites Jest and ESLint dependency ranges | closed |
| [#208](https://github.com/zerocracy/zerocracy-mcp-server/pull/208) | #207 Check the speaker of the productivity prompt | **merged** |
| [#207](https://github.com/zerocracy/zerocracy-mcp-server/issues/207) | The prompts/get test accepts the productivity request as an assistant message | closed |
| [#206](https://github.com/zerocracy/zerocracy-mcp-server/pull/206) | Launch Jest through its JavaScript entry point on Windows | **merged** |
| [#205](https://github.com/zerocracy/zerocracy-mcp-server/issues/205) | The test target passes npm’s Windows shell shim to Node instead of Jest | closed |
| [#199](https://github.com/zerocracy/zerocracy-mcp-server/pull/199) | #196 Preserve the exact product name when building MCP text | **merged** |
| [#198](https://github.com/zerocracy/zerocracy-mcp-server/pull/198) | #197 Document a working Node version for the development checks | **merged** |
| [#197](https://github.com/zerocracy/zerocracy-mcp-server/issues/197) | The documented Node 18 contributor setup fails before Jest can load its config | closed |
| [#196](https://github.com/zerocracy/zerocracy-mcp-server/issues/196) | Generated prompt and resource descriptions alter the quoted product name | closed |
| [#195](https://github.com/zerocracy/zerocracy-mcp-server/pull/195) | #58: build the MCP server with TypeScript 6 | **merged** |
| [#168](https://github.com/zerocracy/zerocracy-mcp-server/pull/168) | #129: package the TypeScript runtime and launch it independently of the working directory | **merged** |
| [#167](https://github.com/zerocracy/zerocracy-mcp-server/pull/167) | #139: reject empty results in mocked resource-list tests | **merged** |
| [#166](https://github.com/zerocracy/zerocracy-mcp-server/pull/166) | #132: deduplicate product resources after normalizing names | **merged** |
| [#164](https://github.com/zerocracy/zerocracy-mcp-server/pull/164) | #128: accept a trailing slash in ZEROCRACY_HOST | **merged** |
| [#163](https://github.com/zerocracy/zerocracy-mcp-server/pull/163) | #127: make the example MCP configuration valid JSON | **merged** |

## zerocracy/sales-deck

| | Title | State |
| --- | --- | --- |
| [#91](https://github.com/zerocracy/sales-deck/pull/91) | #90 Keep both decks on their previous logo when the server returns HTML | open |
| [#90](https://github.com/zerocracy/sales-deck/issues/90) | An HTML error page passes the logo refresh and overwrites the SVG used by both decks | open |
| [#89](https://github.com/zerocracy/sales-deck/pull/89) | #88 Rebuild the founder pitch from the merged reward rules and typography | open |
| [#88](https://github.com/zerocracy/sales-deck/issues/88) | The checked-in founder pitch still promises a fixed fee per pull request | open |
| [#87](https://github.com/zerocracy/sales-deck/pull/87) | #86 Complete the Homebrew setup for building and testing both decks | **merged** |
| [#86](https://github.com/zerocracy/sales-deck/issues/86) | The macOS setup skips the tools and fonts needed to build both decks | closed |
| [#85](https://github.com/zerocracy/sales-deck/pull/85) | #84 Identify each pitch and its language in the generated PDFs | **merged** |
| [#84](https://github.com/zerocracy/sales-deck/issues/84) | The generated pitch PDFs have no document title or language | closed |
| [#83](https://github.com/zerocracy/sales-deck/pull/83) | #82 Isolate the Inkscape logo exports for parallel deck builds | open |
| [#82](https://github.com/zerocracy/sales-deck/issues/82) | Both pitch builds export the same logo files under make -j2 | open |
| [#81](https://github.com/zerocracy/sales-deck/pull/81) | #80 Check the downloaded palette before replacing cached CSS | open |
| [#80](https://github.com/zerocracy/sales-deck/issues/80) | An invalid palette response replaces the last usable CSS before conversion fails | open |
| [#79](https://github.com/zerocracy/sales-deck/pull/79) | #78 Regenerate the tracked founder pitch and check its text against the source | **merged** |
| [#78](https://github.com/zerocracy/sales-deck/issues/78) | The tracked founder-pitch PDF still shows the cover sentence corrected in June | closed |
| [#77](https://github.com/zerocracy/sales-deck/pull/77) | #76 Date the development figures in the sales deck | **merged** |
| [#76](https://github.com/zerocracy/sales-deck/issues/76) | Slide 5 presents November 2025 figures as a rolling 12-month period | closed |
| [#75](https://github.com/zerocracy/sales-deck/pull/75) | #74 Explain when the first repository scan runs | **merged** |
| [#74](https://github.com/zerocracy/sales-deck/issues/74) | Slide 2 promises a scan on installation that the example workflow never triggers | closed |
| [#73](https://github.com/zerocracy/sales-deck/pull/73) | #72 Keep payment labels clear of the arrows on slide 4 | **merged** |
| [#72](https://github.com/zerocracy/sales-deck/issues/72) | Payment arrows overlap the currency labels on slide 4 | closed |
| [#71](https://github.com/zerocracy/sales-deck/pull/71) | Preserve local project notes during make clean | open |
| [#70](https://github.com/zerocracy/sales-deck/pull/70) | Explain how funded projects reward contributions in the founder pitch | **merged** |
| [#69](https://github.com/zerocracy/sales-deck/pull/69) | #68 Retry the PDF build after a failed LaTeX run | open |
| [#68](https://github.com/zerocracy/sales-deck/issues/68) | Make reuses an incomplete PDF after latexmk exits with an error | open |
| [#67](https://github.com/zerocracy/sales-deck/pull/67) | Use the same unit on both sides of the development cost comparison | **merged** |
| [#66](https://github.com/zerocracy/sales-deck/pull/66) | #65 Convert CSS hex colors to six-digit xcolor definitions | **merged** |
| [#65](https://github.com/zerocracy/sales-deck/issues/65) | The palette converter writes invalid xcolor HTML values for CSS shorthand and named colors | closed |
| [#64](https://github.com/zerocracy/sales-deck/pull/64) | Restore the shared sans-serif body font for both pitch documents | **merged** |
| [#63](https://github.com/zerocracy/sales-deck/issues/63) | The shared pitch class loses its sans-serif body font when each document begins | closed |
| [#62](https://github.com/zerocracy/sales-deck/pull/62) | Make the comparison ratings and Zerocracy column readable as text | **merged** |
| [#61](https://github.com/zerocracy/sales-deck/issues/61) | The comparison slide loses all 25 ratings and its fifth column heading when copied as text | closed |
| [#59](https://github.com/zerocracy/sales-deck/issues/59) | GNU Make 3.81 loses the temporary filename while refreshing deck assets | open |
| [#57](https://github.com/zerocracy/sales-deck/pull/57) | #55 Include the build and SVG tools in the Linux setup command | **merged** |
| [#56](https://github.com/zerocracy/sales-deck/pull/56) | #53 Keep the cached asset when a successful download is empty | **merged** |
| [#55](https://github.com/zerocracy/sales-deck/issues/55) | Linux installation instructions omit four commands used to build the decks | closed |
| [#54](https://github.com/zerocracy/sales-deck/pull/54) | #52 Rebuild both decks when the latexmk configuration changes | **merged** |
| [#53](https://github.com/zerocracy/sales-deck/issues/53) | An empty successful asset download replaces the cached logo or palette | closed |
| [#52](https://github.com/zerocracy/sales-deck/issues/52) | Both PDFs remain stale after the latexmk engine configuration changes | closed |
| [#48](https://github.com/zerocracy/sales-deck/pull/48) | Refresh shared logo and palette before building the pitch PDFs | **merged** |
| [#46](https://github.com/zerocracy/sales-deck/pull/46) | Remove both generated PDFs during make clean | **merged** |

## zerocracy/words

| | Title | State |
| --- | --- | --- |
| [#78](https://github.com/zerocracy/words/pull/78) | #77 Distinguish direct contributions from applications to join a team | open |
| [#77](https://github.com/zerocracy/words/issues/77) | How to Earn skips the selection step for products that take applications | open |
| [#76](https://github.com/zerocracy/words/pull/76) | #75 Show how a delay and the minimum affect a bug resolution award | open |
| [#75](https://github.com/zerocracy/words/issues/75) | The L.A.P. guide doesn’t show when a larger delay penalty leaves the award unchanged | open |
| [#74](https://github.com/zerocracy/words/pull/74) | #73 Explain the award and running score in a GitHub notification | open |
| [#73](https://github.com/zerocracy/words/issues/73) | The earning guide does not explain the two scores in a GitHub award comment | open |
| [#72](https://github.com/zerocracy/words/pull/72) | #71 Run the Markdown check on the published guides | open |
| [#71](https://github.com/zerocracy/words/issues/71) | The Markdown workflow skips all the guides under md/ | open |
| [#70](https://github.com/zerocracy/words/pull/70) | #69 Explain the effect of a missing review on the author’s points | open |
| [#69](https://github.com/zerocracy/words/issues/69) | How to Earn omits the effect of an unreviewed merge on the author | open |
| [#68](https://github.com/zerocracy/words/pull/68) | #67 Show how love changes the bonus for an accepted suggestion | open |
| [#67](https://github.com/zerocracy/words/issues/67) | The L.A.P. guide gives no way to estimate the effect of raising love | open |
| [#66](https://github.com/zerocracy/words/pull/66) | #65 Explain how paranoia affects small and large code changes | open |
| [#65](https://github.com/zerocracy/words/issues/65) | The L.A.P. guide misses the size penalty on small changes | open |
| [#64](https://github.com/zerocracy/words/pull/64) | #63 Show how the sample workflow publishes a team report | open |
| [#63](https://github.com/zerocracy/words/issues/63) | How It Works leaves out the steps that turn a scan into a published report | open |
| [#62](https://github.com/zerocracy/words/pull/62) | #61 Explain how accepted and rejected reports affect a contributor's points | open |
| [#61](https://github.com/zerocracy/words/issues/61) | How to Earn describes the reward for accepted reports but omits the rejection rule | open |
| [#60](https://github.com/zerocracy/words/pull/60) | #59 Explain how to enable automatic issue creation for puzzles | open |
| [#59](https://github.com/zerocracy/words/issues/59) | The FAQ omits the setup needed to turn new puzzles into GitHub issues | open |
| [#58](https://github.com/zerocracy/words/pull/58) | #57 Explain the ticket-number branch convention before the first pull request | **merged** |
| [#57](https://github.com/zerocracy/words/issues/57) | The earning guide omits the ticket-number branch step for a first pull request | closed |
| [#56](https://github.com/zerocracy/words/pull/56) | #55 Use a branch-name penalty to explain the anger setting | **merged** |
| [#55](https://github.com/zerocracy/words/issues/55) | The L.A.P. guide describes an anger penalty for lengthy code reviews that the rules do not apply | closed |
| [#54](https://github.com/zerocracy/words/pull/54) | #53 Expose FAQ questions as navigable headings | **merged** |
| [#53](https://github.com/zerocracy/words/issues/53) | The FAQ questions are missing from heading navigation | closed |
| [#52](https://github.com/zerocracy/words/pull/52) | Answer the FAQ about commission on contributor payments | open |
| [#51](https://github.com/zerocracy/words/pull/51) | #50 Answer the contributor FAQ about oversized tasks and work outside code changes | open |
| [#50](https://github.com/zerocracy/words/issues/50) | Two planned contributor questions are hidden in the published FAQ | open |
| [#49](https://github.com/zerocracy/words/pull/49) | Describe repository permissions and the metadata used by the judges | open |
| [#48](https://github.com/zerocracy/words/pull/48) | Show the GitHub sign-in step before opening the project form | **merged** |
| [#47](https://github.com/zerocracy/words/pull/47) | Link the reward screenshot to the GitHub comment it shows | **merged** |
| [#46](https://github.com/zerocracy/words/pull/46) | Identify the default LAP levels and their project settings | open |
| [#45](https://github.com/zerocracy/words/pull/45) | Answer the FAQ about tracking development progress | open |
| [#44](https://github.com/zerocracy/words/pull/44) | Explain how and when a submitted pull request review is recognized | open |
| [#43](https://github.com/zerocracy/words/pull/43) | #42 Describe contributor earnings as a credit to their account | **merged** |
| [#42](https://github.com/zerocracy/words/issues/42) | The earning guide describes an incoming contributor payment as a debit | closed |
| [#41](https://github.com/zerocracy/words/pull/41) | #40 Explain how paranoia affects the fast bug-fix bonus | **merged** |
| [#40](https://github.com/zerocracy/words/issues/40) | The L.A.P. guide describes a review requirement that paranoia does not change | closed |

## zerocracy/brand-book

| | Title | State |
| --- | --- | --- |
| [#125](https://github.com/zerocracy/brand-book/pull/125) | #124 Keep each brand asset refresh in one shell on GNU Make 3.81 | open |
| [#124](https://github.com/zerocracy/brand-book/issues/124) | Refreshing the logo and palette fails on GNU Make 3.81 even with the font installed | open |
| [#123](https://github.com/zerocracy/brand-book/pull/123) | #122 Prevent HTML error pages from replacing the brand book logo | open |
| [#122](https://github.com/zerocracy/brand-book/issues/122) | A successful HTML response replaces the cached brand logo | open |
| [#120](https://github.com/zerocracy/brand-book/pull/120) | #119 Check the font signature before caching the Molot download | open |
| [#119](https://github.com/zerocracy/brand-book/issues/119) | A successful download of an HTML page suppresses every subsequent Molot font retry | open |
| [#118](https://github.com/zerocracy/brand-book/pull/118) | #117 Preserve the cached logo and palette on empty downloads | open |
| [#117](https://github.com/zerocracy/brand-book/issues/117) | An empty response replaces the cached logo or palette even when Make reports success | open |
| [#116](https://github.com/zerocracy/brand-book/pull/116) | #115 Document the four missing neutral colors and the page background | open |
| [#115](https://github.com/zerocracy/brand-book/issues/115) | The Colors page leaves out the background used throughout the brand book | open |
| [#114](https://github.com/zerocracy/brand-book/pull/114) | #113 Convert CSS shorthand and full palette colors to six-digit HTML values | open |
| [#113](https://github.com/zerocracy/brand-book/issues/113) | The palette converter turns valid CSS shorthand into a three-digit xcolor HTML value | open |
| [#112](https://github.com/zerocracy/brand-book/pull/112) | #111 Restrict cleanup to generated brand book files | open |
| [#111](https://github.com/zerocracy/brand-book/issues/111) | Running make clean removes local fonts, archives and IDE settings | open |
| [#110](https://github.com/zerocracy/brand-book/pull/110) | #109 Render the six section headings in PT Sans small capitals | open |
| [#109](https://github.com/zerocracy/brand-book/issues/109) | PT Sans falls back to ordinary lowercase in all six small-cap section headers | open |
| [#108](https://github.com/zerocracy/brand-book/pull/108) | #107 Add PDF bookmarks for the six Brand Book sections | open |
| [#107](https://github.com/zerocracy/brand-book/issues/107) | The published PDF has no bookmarks for its named sections | open |
| [#106](https://github.com/zerocracy/brand-book/pull/106) | Link the logo and palette pages to the reusable brand assets | **merged** |
| [#105](https://github.com/zerocracy/brand-book/pull/105) | #104 Retry the PDF build after a failed LaTeX run | **merged** |
| [#104](https://github.com/zerocracy/brand-book/issues/104) | Make reuses an incomplete PDF after latexmk exits with an error | closed |
| [#103](https://github.com/zerocracy/brand-book/pull/103) | Give the brand book PDF its document title and default language | **merged** |
| [#100](https://github.com/zerocracy/brand-book/issues/100) | GNU Make 3.81 loses the temporary font filename during the brand book build | open |
| [#98](https://github.com/zerocracy/brand-book/pull/98) | Print the palette code below each color swatch | **merged** |
| [#97](https://github.com/zerocracy/brand-book/issues/97) | The published Colors page prints “hex” instead of the seven palette codes | closed |
| [#96](https://github.com/zerocracy/brand-book/pull/96) | #95: Retry the Molot font download after an empty response | **merged** |
| [#95](https://github.com/zerocracy/brand-book/issues/95) | An empty successful font download is cached and prevents retry | closed |
| [#89](https://github.com/zerocracy/brand-book/pull/89) | Refresh logo and palette before deciding whether to rebuild the PDF | **merged** |
| [#88](https://github.com/zerocracy/brand-book/pull/88) | Run PDD on all pushes to master | **merged** |
| [#87](https://github.com/zerocracy/brand-book/pull/87) | #79: discard failed font downloads before retrying | **merged** |
| [#86](https://github.com/zerocracy/brand-book/pull/86) | Rebuild the brand book when latexmk configuration changes | **merged** |

## objectionary/eo-lsp-server

| | Title | State |
| --- | --- | --- |
| [#583](https://github.com/objectionary/eo-lsp-server/pull/583) | #471: recognize auto-named body bindings and their handles | **merged** |
| [#582](https://github.com/objectionary/eo-lsp-server/pull/582) | #474: parse fragile dispatch in chains and reversed calls | **merged** |
| [#580](https://github.com/objectionary/eo-lsp-server/pull/580) | #473: recognize the EO terminator and identity heads | **merged** |
| [#579](https://github.com/objectionary/eo-lsp-server/pull/579) | #487: pin the actionlint downloader to its release revision | **merged** |
| [#578](https://github.com/objectionary/eo-lsp-server/pull/578) | #486: pin the PDD workflow action to the reviewed revision | **merged** |
| [#577](https://github.com/objectionary/eo-lsp-server/pull/577) | #468: parse receiver parameters in EO formation heads | **merged** |
| [#576](https://github.com/objectionary/eo-lsp-server/pull/576) | #466: parse the program header and all top-level objects | **merged** |
| [#575](https://github.com/objectionary/eo-lsp-server/pull/575) | #458: split multiline semantic tokens at line boundaries | **merged** |
| [#574](https://github.com/objectionary/eo-lsp-server/pull/574) | #454: remove compatibility assertions that do not exercise the server | **merged** |
| [#551](https://github.com/objectionary/eo-lsp-server/pull/551) | Track text blocks even when the opener indentation is invalid | **merged** |
| [#550](https://github.com/objectionary/eo-lsp-server/pull/550) | Report trailing whitespace in source and text-block lines | **merged** |
| [#549](https://github.com/objectionary/eo-lsp-server/pull/549) | Accept one trailing blank line after the top-level object | **merged** |
| [#548](https://github.com/objectionary/eo-lsp-server/pull/548) | Read CRLF source lines without including the terminator | **merged** |
| [#547](https://github.com/objectionary/eo-lsp-server/pull/547) | Emit the final source token once when no newline follows | **merged** |
| [#546](https://github.com/objectionary/eo-lsp-server/pull/546) | Discard diagnostics computed with superseded settings | **merged** |
| [#545](https://github.com/objectionary/eo-lsp-server/pull/545) | Clear diagnostics when a document closes | **merged** |
| [#544](https://github.com/objectionary/eo-lsp-server/pull/544) | Recover diagnostics after a configuration request fails | **merged** |
| [#543](https://github.com/objectionary/eo-lsp-server/pull/543) | Map the current PHI token for semantic highlighting | **merged** |
| [#542](https://github.com/objectionary/eo-lsp-server/pull/542) | Negotiate semantic token registration with client capabilities | **merged** |
| [#541](https://github.com/objectionary/eo-lsp-server/pull/541) | Extract symbol names from their declaration tokens | **merged** |
| [#540](https://github.com/objectionary/eo-lsp-server/pull/540) | Keep descendants of nested document symbols | **merged** |
| [#539](https://github.com/objectionary/eo-lsp-server/pull/539) | Publish lexer recognition errors as diagnostics | **merged** |
| [#538](https://github.com/objectionary/eo-lsp-server/pull/538) | Fall back to the default for invalid diagnostic limits | **merged** |
| [#537](https://github.com/objectionary/eo-lsp-server/pull/537) | Retry grammar token loading after a failed read | **merged** |
| [#510](https://github.com/objectionary/eo-lsp-server/issues/510) | A delayed configuration response overwrites diagnostics computed with newer settings | closed |
| [#509](https://github.com/objectionary/eo-lsp-server/issues/509) | Document symbol names come from string contents and truncate valid Unicode identifiers | closed |
| [#508](https://github.com/objectionary/eo-lsp-server/issues/508) | Document symbols omit every descendant below a nested object | closed |
| [#507](https://github.com/objectionary/eo-lsp-server/issues/507) | Lexer recognition errors are discarded before diagnostics are published | closed |

## zerocracy/swarm-template

| | Title | State |
| --- | --- | --- |
| [#381](https://github.com/zerocracy/swarm-template/pull/381) | #380 Check the exit status when judges update fails | **merged** |
| [#380](https://github.com/zerocracy/swarm-template/issues/380) | Entry tests still pass if a failed judges update is reported as a success | closed |
| [#373](https://github.com/zerocracy/swarm-template/pull/373) | #372 Check for a YAML test in every judge directory | **merged** |
| [#372](https://github.com/zerocracy/swarm-template/issues/372) | The full build passes when a new judge has no YAML test | closed |
| [#370](https://github.com/zerocracy/swarm-template/pull/370) | #369 Reject blank job identifiers before invoking judges | open |
| [#369](https://github.com/zerocracy/swarm-template/issues/369) | Whitespace-only job IDs reach judges as empty IDs | open |
| [#367](https://github.com/zerocracy/swarm-template/pull/367) | #366 Identify the workflow badge when adopting the swarm template | open |
| [#366](https://github.com/zerocracy/swarm-template/issues/366) | The build badge in an adopted swarm reports CI status for the upstream template | open |
| [#365](https://github.com/zerocracy/swarm-template/pull/365) | #364 Document the Alpine native gem platform in the Quick Start | open |
| [#364](https://github.com/zerocracy/swarm-template/issues/364) | Quick Start cannot resolve the locked native gems on x86-64 Alpine Linux | open |
| [#363](https://github.com/zerocracy/swarm-template/pull/363) | #362 Explain convergence when judges change existing facts | open |
| [#362](https://github.com/zerocracy/swarm-template/issues/362) | The judge introduction describes convergence by counting new facts instead of all changes | open |
| [#361](https://github.com/zerocracy/swarm-template/pull/361) | #360 Explain how to configure review ownership in an adopted swarm | open |
| [#360](https://github.com/zerocracy/swarm-template/issues/360) | The template leaves adopted repositories without a valid code owner for review requests | open |
| [#359](https://github.com/zerocracy/swarm-template/pull/359) | #358 Measure PR size from the diff against its target branch | open |
| [#358](https://github.com/zerocracy/swarm-template/issues/358) | The contribution checklist includes base branch history in the PR size check | open |
| [#356](https://github.com/zerocracy/swarm-template/pull/356) | #355 Run the template’s checks on the adopting repository’s default branch | open |
| [#355](https://github.com/zerocracy/swarm-template/issues/355) | Eight template workflows skip pull requests targeting a default branch named main | open |
| [#354](https://github.com/zerocracy/swarm-template/pull/354) | Show how to run the sample swarm on a local factbase | open |
| [#353](https://github.com/zerocracy/swarm-template/issues/353) | Quick Start does not show how to run the shipped swarm on local data | open |
| [#352](https://github.com/zerocracy/swarm-template/pull/352) | Give the tutorial judge its own observable business rule | open |
| [#351](https://github.com/zerocracy/swarm-template/issues/351) | The tutorial judge repeats the existing say-hello rule and makes no distinguishable change | open |
| [#348](https://github.com/zerocracy/swarm-template/pull/348) | #347: Cover mixed fact eligibility in the say-hello judge | **merged** |
| [#347](https://github.com/zerocracy/swarm-template/issues/347) | The say-hello tests stay green when the judge greets facts without hi | closed |
| [#345](https://github.com/zerocracy/swarm-template/issues/345) | The Bashate workflow skips .bash files that trigger it | open |
| [#322](https://github.com/zerocracy/swarm-template/pull/322) | #296: remove the unsupported Docker build instruction | **merged** |

## Hazyshades/Sendly-Test-Repo

| | Title | State |
| --- | --- | --- |
| [#157](https://github.com/Hazyshades/Sendly-Test-Repo/pull/157) | fix: add guarded keyboard form submission for uploads | **merged** |
| [#156](https://github.com/Hazyshades/Sendly-Test-Repo/pull/156) | feat: validate drag-and-drop uploads through shared path | **merged** |
| [#155](https://github.com/Hazyshades/Sendly-Test-Repo/pull/155) | fix: label file inputs and link upload feedback | **merged** |
| [#154](https://github.com/Hazyshades/Sendly-Test-Repo/pull/154) | fix: safely normalize invalid maxSizeMB values | **merged** |
| [#153](https://github.com/Hazyshades/Sendly-Test-Repo/pull/153) | fix: show friendly upload transport errors | **merged** |
| [#152](https://github.com/Hazyshades/Sendly-Test-Repo/pull/152) | build(types): add strict TypeScript checking | **merged** |
| [#151](https://github.com/Hazyshades/Sendly-Test-Repo/pull/151) | refactor: centralize uploads in useFileUpload | **merged** |
| [#150](https://github.com/Hazyshades/Sendly-Test-Repo/pull/150) | fix(upload): enforce accepted MIME and extension rules | **merged** |
| [#149](https://github.com/Hazyshades/Sendly-Test-Repo/pull/149) | fix: remove individual files without stale previews | **merged** |
| [#148](https://github.com/Hazyshades/Sendly-Test-Repo/pull/148) | fix(upload): consolidate duplicate implementation | **merged** |
| [#147](https://github.com/Hazyshades/Sendly-Test-Repo/pull/147) | fix: reject oversized files in Login before upload | **merged** |
| [#146](https://github.com/Hazyshades/Sendly-Test-Repo/pull/146) | fix(login): make upload endpoint configurable | **merged** |
| [#145](https://github.com/Hazyshades/Sendly-Test-Repo/pull/145) | docs: update bounty claims for ARC Testnet | **merged** |
| [#144](https://github.com/Hazyshades/Sendly-Test-Repo/pull/144) | fix: make issue reference CLI argument-driven | **merged** |
| [#143](https://github.com/Hazyshades/Sendly-Test-Repo/pull/143) | fix(test): unify FileUpload validation contract | **merged** |
| [#142](https://github.com/Hazyshades/Sendly-Test-Repo/pull/142) | fix: prevent synchronous duplicate upload submissions | **merged** |
| [#141](https://github.com/Hazyshades/Sendly-Test-Repo/pull/141) | ci: run tests and optional typecheck on pushes and PRs | **merged** |
| [#139](https://github.com/Hazyshades/Sendly-Test-Repo/pull/139) | fix: abort uploads safely on unmount | **merged** |
| [#138](https://github.com/Hazyshades/Sendly-Test-Repo/pull/138) | fix(test): repair and deduplicate file upload suite | **merged** |

## tenstorrent/tt-metal

| | Title | State |
| --- | --- | --- |
| [#69230](https://github.com/tenstorrent/tt-metal/pull/69230) | [Bug fix] matmul: read a fused bias by page id unless it is sharded like the DRAM width-sharded weight | **merged** |
| [#64094](https://github.com/tenstorrent/tt-metal/pull/64094) | [Bug fix] matmul with a sharded in0: zero K padding on the Reuse path, reject multi-tile transpose_a | **merged** |
| [#62227](https://github.com/tenstorrent/tt-metal/pull/62227) | [Bug fix] ternary: broadcast a rank-1 operand across rows (where, addcmul, addcdiv, lerp, mac) | **merged** |
| [#61997](https://github.com/tenstorrent/tt-metal/pull/61997) | [Bug fix] Qwen3-Embedding: embed each request from its own last real token in a padded batch | **merged** |
| [#60357](https://github.com/tenstorrent/tt-metal/pull/60357) | [Performance] binary_ng/ternary: replicate the bfloat16 broadcast row with local NoC copies | **merged** |
| [#59763](https://github.com/tenstorrent/tt-metal/pull/59763) | [Bug fix] pow/rpow (fp32): error no longer grows with \|y·log2 x\| (362 → 4 ULP) | **merged** |
| [#59761](https://github.com/tenstorrent/tt-metal/issues/59761) | [ops]: fp32 ttnn.pow / ttnn.rpow error grows with \|y * log2 x\| (362 ULP on a random sweep) | closed |
| [#52856](https://github.com/tenstorrent/tt-metal/pull/52856) | [ttnn] logaddexp: overflow-safe fused SFPU implementation | **merged** |
| [#52614](https://github.com/tenstorrent/tt-metal/issues/52614) | normalize_hw / std_hw / var_hw: the variance composite returns an exact 0 below \|x-mean\| ~1e-19 and saturates above ~1.8e19 | open |
| [#52613](https://github.com/tenstorrent/tt-metal/pull/52613) | fix(eltwise): drop the stale input-domain guard from sinh_bw and cosh_bw (6 and 8 fewer ops per call) | **merged** |
| [#52612](https://github.com/tenstorrent/tt-metal/issues/52612) | [ttnn]: sinh_bw / cosh_bw pay for a redundant input-domain guard that also returns inf where the forward op is finite | closed |
| [#52611](https://github.com/tenstorrent/tt-metal/pull/52611) | fix(eltwise): invert the divisor instead of its square in three backward composites (same op count) | **merged** |
| [#52376](https://github.com/tenstorrent/tt-metal/issues/52376) | [ttnn]: backward composites invert the divisor's square, losing the gradient for \|x\| < 1.08e-19 and again for \|x\| > 2^63 | closed |
| [#52144](https://github.com/tenstorrent/tt-metal/pull/52144) | [Bug fix] fix(eltwise): rpow_bw differentiates x**e instead of e**x | **merged** |
| [#52131](https://github.com/tenstorrent/tt-metal/issues/52131) | The four tickets that blocked numeric_stable in #27995 are all closed; two of the four excepted softmax entry points still default to false and return all zeros above \|x\| ~85 | open |
| [#52094](https://github.com/tenstorrent/tt-metal/issues/52094) | ttnn.div returns 0 for large denominators — a/a is 0 instead of 1 | open |
| [#52038](https://github.com/tenstorrent/tt-metal/issues/52038) | [ttnn]: tril/triu are composed as a mask multiply, so an inf in the masked region becomes NaN instead of 0 (fp32) | open |

## objectionary/eo

| | Title | State |
| --- | --- | --- |
| [#10115](https://github.com/objectionary/eo/pull/10115) | #10114: Isolate XMIR schema overrides in parser tests | **merged** |
| [#10114](https://github.com/objectionary/eo/issues/10114) | Concurrent parser tests can validate XMIR against a deleted temporary schema | closed |
| [#10113](https://github.com/objectionary/eo/pull/10113) | #8709: Remove the retired timestamp-based cache footprint | **merged** |
| [#10112](https://github.com/objectionary/eo/pull/10112) | #8819: Share the top-level marker scan with inline phi | **merged** |
| [#10111](https://github.com/objectionary/eo/pull/10111) | #8818: Inspect only-phi openness without advancing the emission reader | **merged** |
| [#10110](https://github.com/objectionary/eo/pull/10110) | #8716: Remove the unused XSL byte-to-string decoder | **merged** |
| [#10109](https://github.com/objectionary/eo/pull/10109) | #8614: Remove ParseError round-trip tests and clarify underline failures | **merged** |
| [#10017](https://github.com/objectionary/eo/pull/10017) | fix(#8582): avoid redundant scans during unplacement | **merged** |
| [#9930](https://github.com/objectionary/eo/pull/9930) | fix(#8613): share identifier and fragile-dispatch checks | **merged** |
| [#9929](https://github.com/objectionary/eo/pull/9929) | fix(#8604): reuse chain emission and suffix marks | **merged** |
| [#9928](https://github.com/objectionary/eo/pull/9928) | fix(#8713): remove the unused before-stars transformation | **merged** |
| [#9927](https://github.com/objectionary/eo/pull/9927) | fix(#8579): avoid redundant scans during placement | **merged** |
| [#9926](https://github.com/objectionary/eo/pull/9926) | fix(#8600): reuse dispatch parsing and argument emission | **merged** |
| [#9925](https://github.com/objectionary/eo/pull/9925) | fix(#9915): reject noninteger tuple indexes before traversal | **merged** |
| [#9924](https://github.com/objectionary/eo/pull/9924) | fix(#9912): terminate invalid chunk slot operations | **merged** |
| [#9923](https://github.com/objectionary/eo/pull/9923) | fix(#9914): document the message argument of fallback callbacks | **merged** |
| [#9922](https://github.com/objectionary/eo/pull/9922) | fix(#9913): preserve exact dividends in zero-division diagnostics | **merged** |

## objectionary/eo-graphs

| | Title | State |
| --- | --- | --- |
| [#134](https://github.com/objectionary/eo-graphs/pull/134) | #80: select Prim edges across the full int weight range | **merged** |
| [#133](https://github.com/objectionary/eo-graphs/pull/133) | #41: spell Ford-Fulkerson consistently in Java and C++ | **merged** |
| [#132](https://github.com/objectionary/eo-graphs/pull/132) | #60: pin the EO CLI used by the make workflow | **merged** |
| [#124](https://github.com/objectionary/eo-graphs/pull/124) | Preserve zero-weight and lightest parallel edges in C++ Prim | **merged** |
| [#123](https://github.com/objectionary/eo-graphs/pull/123) | Link GraphGenerator in the canonical repository | **merged** |
| [#121](https://github.com/objectionary/eo-graphs/pull/121) | Validate the vertex count before using fixed flow storage | **merged** |
| [#119](https://github.com/objectionary/eo-graphs/pull/119) | Reject disconnected graphs in Java PrimMST | **merged** |
| [#117](https://github.com/objectionary/eo-graphs/pull/117) | Normalize sparse vertex labels in Java spanning trees | **merged** |
| [#115](https://github.com/objectionary/eo-graphs/pull/115) | Save algorithm output from every run fixture | **merged** |
| [#114](https://github.com/objectionary/eo-graphs/pull/114) | Build Java classes at their declared Makefile targets | **merged** |
| [#113](https://github.com/objectionary/eo-graphs/pull/113) | Reject invalid GraphGenerator command-line arguments | **merged** |
| [#112](https://github.com/objectionary/eo-graphs/pull/112) | Report an unrepresentable Prim spanning-tree weight | **merged** |
| [#111](https://github.com/objectionary/eo-graphs/pull/111) | Compare Kruskal edge weights without subtraction overflow | **merged** |
| [#110](https://github.com/objectionary/eo-graphs/pull/110) | Preserve parallel capacities and large maximum flows | **merged** |
| [#109](https://github.com/objectionary/eo-graphs/pull/109) | Keep the lightest parallel edge in C++ Dijkstra | **merged** |

## objectionary/eolang.sty

| | Title | State |
| --- | --- | --- |
| [#223](https://github.com/objectionary/eolang.sty/pull/223) | Preserve literal TeX examples when replacing formulas | **merged** |
| [#222](https://github.com/objectionary/eolang.sty/pull/222) | Load generated fragments from percent-containing paths | **merged** |
| [#221](https://github.com/objectionary/eolang.sty/pull/221) | Recognize CRLF equation environments and closing tags at EOF | **merged** |
| [#220](https://github.com/objectionary/eolang.sty/pull/220) | Match whitespace after TeX control words | **merged** |
| [#219](https://github.com/objectionary/eolang.sty/pull/219) | Read generated fragments from literal directory paths | **merged** |
| [#218](https://github.com/objectionary/eolang.sty/pull/218) | Reject extra positional file paths | **merged** |
| [#217](https://github.com/objectionary/eolang.sty/pull/217) | Use the requested release date when tagging | **merged** |
| [#216](https://github.com/objectionary/eolang.sty/pull/216) | Run each CTAN pre-action test once | **merged** |
| [#215](https://github.com/objectionary/eolang.sty/pull/215) | Fail when the rewritten output cannot be saved | **merged** |

## APN-Network/bugs

| | Title | State |
| --- | --- | --- |
| [#204](https://github.com/APN-Network/bugs/issues/204) | Reward docs describe an email claim, but 0crat points reporters at a Zerocracy account, and neither document mentions the other | closed |
| [#203](https://github.com/APN-Network/bugs/issues/203) | lang cookie is set without the Secure attribute, so it is sent over plaintext HTTP | closed |
| [#202](https://github.com/APN-Network/bugs/issues/202) | CSP script-src ends in `https:`, which allows any HTTPS host and cancels the per-request nonce | closed |
| [#201](https://github.com/APN-Network/bugs/issues/201) | Every page loads jQuery from cdnjs and never calls it, adding a third-party request for nothing | closed |
| [#200](https://github.com/APN-Network/bugs/issues/200) | Mock phone status bar shows UTC to every visitor, so the clock is wrong outside UTC+0 | closed |
| [#199](https://github.com/APN-Network/bugs/issues/199) | Privacy policy's only mention of cookies is a denial, but apn.tech sets a one-year lang cookie | open |
| [#198](https://github.com/APN-Network/bugs/issues/198) | Site language lives only in a cookie, so four of the five locales have no URL and cannot be indexed | closed |
| [#197](https://github.com/APN-Network/bugs/issues/197) | apn.tech sends no Strict-Transport-Security header, so the first visit is downgradeable | closed |
| [#195](https://github.com/APN-Network/bugs/issues/195) | Homepage password field has no accessible name: placeholder is its only label | closed |

## jcabi/jcabi-xml

| | Title | State |
| --- | --- | --- |
| [#577](https://github.com/jcabi/jcabi-xml/pull/577) | #559: Keep merged namespace contexts in registerNs | **merged** |
| [#562](https://github.com/jcabi/jcabi-xml/pull/562) | Fix StrictXML fixtures that fail schema validation | **merged** |
| [#561](https://github.com/jcabi/jcabi-xml/issues/561) | Two StrictXML fixtures fail validation when their online checks allow tests to run | closed |
| [#560](https://github.com/jcabi/jcabi-xml/pull/560) | Preserve terminating XSL message text in transformation exceptions | **merged** |
| [#559](https://github.com/jcabi/jcabi-xml/issues/559) | registerNs discards previously merged namespace contexts | closed |
| [#558](https://github.com/jcabi/jcabi-xml/issues/558) | XPath result subList rejects the valid exclusive upper bound size() | closed |
| [#557](https://github.com/jcabi/jcabi-xml/issues/557) | Equal XMLDocument instances have different hash codes and become duplicate HashSet entries | closed |

## objectionary/eoc

| | Title | State |
| --- | --- | --- |
| [#1485](https://github.com/objectionary/eoc/pull/1485) | #1483: run npm test on Windows without breaking POSIX glob quoting | **merged** |
| [#1484](https://github.com/objectionary/eoc/pull/1484) | #1480: include API version in the default OpenAI URL | **merged** |
| [#1483](https://github.com/objectionary/eoc/issues/1483) | npm test passes a literal single-quoted glob to Mocha on Windows | closed |
| [#1482](https://github.com/objectionary/eoc/pull/1482) | #1427: document an executable single-test example | **merged** |
| [#1481](https://github.com/objectionary/eoc/pull/1481) | #1244: keep progress output out of redirected stdout | **merged** |
| [#1480](https://github.com/objectionary/eoc/issues/1480) | generate_comments uses an OpenAI base URL without /v1 by default | closed |
| [#1479](https://github.com/objectionary/eoc/pull/1479) | #1417: cache parser availability checks per process | **merged** |

## jcabi/jcabi-urn

| | Title | State |
| --- | --- | --- |
| [#139](https://github.com/jcabi/jcabi-urn/pull/139) | #137: exclude the terminal wildcard when parsing URN parameters | **merged** |
| [#120](https://github.com/jcabi/jcabi-urn/pull/120) | #117: report reserved namespaces as invalid without throwing | **merged** |
| [#119](https://github.com/jcabi/jcabi-urn/pull/119) | #116: preserve low bytes in escaped URN components | **merged** |
| [#118](https://github.com/jcabi/jcabi-urn/issues/118) | `param(name, value)` interprets delimiters in the name as additional query parameters | closed |
| [#117](https://github.com/jcabi/jcabi-urn/issues/117) | `URN.isValid` throws for the reserved `urn` namespace instead of returning false | closed |
| [#116](https://github.com/jcabi/jcabi-urn/issues/116) | `encode` omits the leading zero for bytes below 0x10, corrupting NSS round trips | closed |

## objectionary/xax

| | Title | State |
| --- | --- | --- |
| [#285](https://github.com/objectionary/xax/pull/285) | #231: pin PDD and XML lint actions to immutable revisions | **merged** |
| [#276](https://github.com/objectionary/xax/pull/276) | #217: Evaluate false skip flags normally | **merged** |
| [#275](https://github.com/objectionary/xax/pull/275) | #216: Evaluate the decorated story output | **merged** |
| [#274](https://github.com/objectionary/xax/pull/274) | #245: Reject stories without XPath assertions | **merged** |
| [#273](https://github.com/objectionary/xax/pull/273) | #224: Handle fresh descriptions and incompatible matcher values | **merged** |
| [#272](https://github.com/objectionary/xax/pull/272) | #215: Interpret stylesheet locations as file URIs | **merged** |

## cqfn/aibolit

| | Title | State |
| --- | --- | --- |
| [#1423](https://github.com/cqfn/aibolit/issues/1423) | PublicStaticMethod misses implicitly public static interface methods | open |
| [#1422](https://github.com/cqfn/aibolit/issues/1422) | ArrayAsArgument misses array-typed varargs parameters in methods and constructors | open |
| [#1421](https://github.com/cqfn/aibolit/issues/1421) | MutableIndex raises AttributeError for valid loop bodies containing object construction | open |
| [#1420](https://github.com/cqfn/aibolit/issues/1420) | MethodSiblings misses a sibling pair when an unrelated method comes first | open |
| [#1419](https://github.com/cqfn/aibolit/issues/1419) | SendNull omits direct null arguments in superclass method and constructor calls | open |
| [#1418](https://github.com/cqfn/aibolit/issues/1418) | ClassicGetter raises StopIteration for a valid return this statement | open |

## gonka-ai/gonka

| | Title | State |
| --- | --- | --- |
| [#2508](https://github.com/gonka-ai/gonka/issues/2508) | [BUG] Testermint starts multiple devshardctl proxies on the first escrow | open |
| [#2459](https://github.com/gonka-ai/gonka/issues/2459) | [BUG] fees: `chargeExtraGas` and `ChargeStaticGas` read only a message's first fee rule | open |
| [#2377](https://github.com/gonka-ai/gonka/pull/2377) | docs(gateway): say the owed timeout votes gauge counts error-miss claims | **merged** |
| [#2362](https://github.com/gonka-ai/gonka/pull/2362) | fix(devshard): handle every Unimplemented episode of the host-event feed | **merged** |
| [#1965](https://github.com/gonka-ai/gonka/issues/1965) | [BUG] Incomplete JSON clock timestamps produce a false divergence sample | open |

## objectionary/eo-vscode

| | Title | State |
| --- | --- | --- |
| [#212](https://github.com/objectionary/eo-vscode/pull/212) | Repair E2E fixtures and prepare grammar before testing | **merged** |
| [#210](https://github.com/objectionary/eo-vscode/pull/210) | #207: reject interrupted grammar downloads | **merged** |
| [#209](https://github.com/objectionary/eo-vscode/issues/209) | Grammar URLs containing a query string fail on Windows because the query becomes part of the filename | closed |
| [#208](https://github.com/objectionary/eo-vscode/issues/208) | Extension permits VS Code versions that the language client rejects at startup | closed |
| [#207](https://github.com/objectionary/eo-vscode/issues/207) | Interrupted grammar download exits successfully without generating the syntax JSON | closed |

## EazyHood/DealRift

| | Title | State |
| --- | --- | --- |
| [#29](https://github.com/EazyHood/DealRift/pull/29) | Redesign DealRift around an artwork-led game library | **merged** |
| [#26](https://github.com/EazyHood/DealRift/pull/26) | Añadir filtro de menor precio en USD entre países | **merged** |
| [#25](https://github.com/EazyHood/DealRift/pull/25) | Añadir PlayStation y Xbox con filtros, catálogo gratuito y seguimiento | **merged** |
| [#23](https://github.com/EazyHood/DealRift/pull/23) | Añadir biblioteca persistente, alertas de precio y asistente de compra | **merged** |
| [#22](https://github.com/EazyHood/DealRift/pull/22) | fix: make Windows executable downloads visible | **merged** |

## objectionary/jeo-maven-plugin

| | Title | State |
| --- | --- | --- |
| [#2093](https://github.com/objectionary/jeo-maven-plugin/pull/2093) | #1604: Allow a fixed timestamp for reproducible XMIR disassembly | **merged** |
| [#2075](https://github.com/objectionary/jeo-maven-plugin/pull/2075) | #1627: remove the unused stack-size property from Maven projects | **merged** |
| [#2073](https://github.com/objectionary/jeo-maven-plugin/pull/2073) | #1603: verify opcode lookups against ASM instruction constants | **merged** |
| [#1912](https://github.com/objectionary/jeo-maven-plugin/pull/1912) | #1873: preserve literal plus and percent signs in JVM names | **merged** |

## ScrollPrize/villa

| | Title | State |
| --- | --- | --- |
| [#1585](https://github.com/ScrollPrize/villa/pull/1585) | get_ink_metrics: ask for fork only where fork exists | **merged** |
| [#1584](https://github.com/ScrollPrize/villa/pull/1584) | spiral: the CUDA torch index is gated to Linux, so Windows installs a CPU-only build | **merged** |
| [#1583](https://github.com/ScrollPrize/villa/issues/1583) | get_ink_metrics.py: the fork guard is dead code, and on Windows every fold dies after the expensive prep | closed |
| [#1581](https://github.com/ScrollPrize/villa/pull/1581) | Scroll 3 is catalogued under 54 keV but its only volume is the 53 keV… | **merged** |

## sourcey/startup-credits

| | Title | State |
| --- | --- | --- |
| [#51](https://github.com/sourcey/startup-credits/pull/51) | catalog: add Braintrust for Startups | **merged** |
| [#49](https://github.com/sourcey/startup-credits/pull/49) | catalog: add Laioutr Startup Program | **merged** |
| [#48](https://github.com/sourcey/startup-credits/pull/48) | catalog: add HelpLook Startup Program | **merged** |
| [#40](https://github.com/sourcey/startup-credits/pull/40) | catalog: add GitBook Startups Program | **merged** |

## CALLE-AI/call-e-integrations

| | Title | State |
| --- | --- | --- |
| [#73](https://github.com/CALLE-AI/call-e-integrations/pull/73) | fix(cli): reject non-numeric --timeout-seconds instead of passing NaN downstream | **merged** |
| [#72](https://github.com/CALLE-AI/call-e-integrations/pull/72) | fix(core): stop an unreadable token expiry meaning "never expires" | **merged** |
| [#71](https://github.com/CALLE-AI/call-e-integrations/pull/71) | fix(cli): stop cmd.exe mangling the OAuth URL on Windows (auth login silently fails) | **merged** |
| [#70](https://github.com/CALLE-AI/call-e-integrations/pull/70) | fix: make the plugin/skill validators work on Windows (6 failing tests -> 0) | **merged** |

## jcabi/jcabi-immutable

| | Title | State |
| --- | --- | --- |
| [#134](https://github.com/jcabi/jcabi-immutable/issues/134) | ArraySortedSet membership ignores its comparator and disagrees with updates | closed |
| [#133](https://github.com/jcabi/jcabi-immutable/issues/133) | ArrayMap silently drops distinct Comparable keys that compare as zero | closed |
| [#132](https://github.com/jcabi/jcabi-immutable/issues/132) | Collection equality and hashing violate List, Set and Map contracts | open |
| [#131](https://github.com/jcabi/jcabi-immutable/issues/131) | toArray(T[]) returns Object[] unless the supplied array has exactly the collection size | closed |

## codepacct/codepact-action

| | Title | State |
| --- | --- | --- |
| [#120](https://github.com/codepacct/codepact-action/pull/120) | test: cover reserved characters in one workflow annotation | **merged** |
| [#106](https://github.com/codepacct/codepact-action/pull/106) | test: verify write-baseline preserves existing files on retry | **merged** |
| [#107](https://github.com/codepacct/codepact-action/pull/107) | test: check the input name and original value in boolean errors | **merged** |

## objectionary/jucs

| | Title | State |
| --- | --- | --- |
| [#171](https://github.com/objectionary/jucs/pull/171) | #114: cover fixture discovery inside a directory containing a dot | **merged** |
| [#168](https://github.com/objectionary/jucs/pull/168) | #89: Report fixture expectations in the correct assertion order | **merged** |
| [#167](https://github.com/objectionary/jucs/pull/167) | #142: Traverse directories before applying resource globs | **merged** |

## jcabi/jcabi-manifests

| | Title | State |
| --- | --- | --- |
| [#150](https://github.com/jcabi/jcabi-manifests/pull/150) | #117: make the manifest Javadoc example compile | **merged** |
| [#149](https://github.com/jcabi/jcabi-manifests/issues/149) | A null thread context class loader makes the first use of `Manifests` fail permanently for that defining class loader | closed |
| [#148](https://github.com/jcabi/jcabi-manifests/issues/148) | `Manifests.append()` leaves later streams open when an earlier manifest cannot be parsed | closed |

## Mudlet/Mudlet

| | Title | State |
| --- | --- | --- |
| [#9615](https://github.com/Mudlet/Mudlet/pull/9615) | fix: table.n_collect drops values that match an index | **merged** |
| [#9614](https://github.com/Mudlet/Mudlet/pull/9614) | fix: compare() no longer rejects tables that hold false | **merged** |
| [#9613](https://github.com/Mudlet/Mudlet/pull/9613) | fix: stop table.union modifying a table it was given | **merged** |

## mark3labs/mcp-go

| | Title | State |
| --- | --- | --- |
| [#1622](https://github.com/mark3labs/mcp-go/issues/1622) | docs: explain what simple_client --http does during discovery | closed |
| [#1621](https://github.com/mark3labs/mcp-go/pull/1621) | docs: inspect a StreamableHTTP server with the simple client | closed unmerged |

## EazyHood/AppCloner

| | Title | State |
| --- | --- | --- |
| [#3](https://github.com/EazyHood/AppCloner/pull/3) | Clones no longer inherit AppCloner's PyInstaller environment | open |
| [#1](https://github.com/EazyHood/AppCloner/pull/1) | v4: rebuild the launch engine, icons and isolation | **merged** |

## zerocracy/.github

| | Title | State |
| --- | --- | --- |
| [#2](https://github.com/zerocracy/.github/pull/2) | Offer a Zerocracy vitals starter in the organization's workflow gallery | open |
| [#1](https://github.com/zerocracy/.github/pull/1) | Explain how the organization’s example report is rendered and published | **merged** |

## objectionary/reo

| | Title | State |
| --- | --- | --- |
| [#298](https://github.com/objectionary/reo/pull/298) | #270: embed snapshot templates for library consumers | **merged** |
| [#297](https://github.com/objectionary/reo/pull/297) | #268: pin the PDD and XML checker action revisions | **merged** |

## jcabi/jcabi-dynamo

| | Title | State |
| --- | --- | --- |
| [#622](https://github.com/jcabi/jcabi-dynamo/pull/622) | #614: reject second AwsIterator.remove() until next() succeeds | **merged** |
| [#589](https://github.com/jcabi/jcabi-dynamo/pull/589) | #519: count all pages in queries and scans | **merged** |

## objectionary/wpa

| | Title | State |
| --- | --- | --- |
| [#127](https://github.com/objectionary/wpa/pull/127) | fix(#86): discover only XMIR source files | **merged** |
| [#126](https://github.com/objectionary/wpa/pull/126) | fix(#88): snapshot caller-owned source maps | **merged** |

## objectionary/game-of-life

| | Title | State |
| --- | --- | --- |
| [#94](https://github.com/objectionary/game-of-life/pull/94) | Accept slow CLI arguments without the optional batch flag | **merged** |
| [#93](https://github.com/objectionary/game-of-life/pull/93) | Return failure for invalid fast CLI arguments | **merged** |

## axelarnetwork/axelar-docs

| | Title | State |
| --- | --- | --- |
| [#1491](https://github.com/axelarnetwork/axelar-docs/pull/1491) | docs: show how to find the source log index for a GMP call | open |

## availproject/docs

| | Title | State |
| --- | --- | --- |
| [#115](https://github.com/availproject/docs/pull/115) | docs: pair each VectorX bridge API with its Ethereum network | open |

## xssnick/tonutils-go

| | Title | State |
| --- | --- | --- |
| [#407](https://github.com/xssnick/tonutils-go/pull/407) | docs: explain the balance check in the testnet wallet example | open |

## thedaviddias/llms-txt-hub

| | Title | State |
| --- | --- | --- |
| [#4356](https://github.com/thedaviddias/llms-txt-hub/pull/4356) | feat(content): add the Chain.Love developer directory | open |

## yybmion/public-apis-4Kr

| | Title | State |
| --- | --- | --- |
| [#114](https://github.com/yybmion/public-apis-4Kr/pull/114) | 블록체인 목록에 Chain.Love 네트워크 조회 API 추가 | open |

## llf007/public-apis-cn

| | Title | State |
| --- | --- | --- |
| [#177](https://github.com/llf007/public-apis-cn/pull/177) | 在区块链分类中添加 Base 网络的 API 服务商查询接口 | closed unmerged |

## WangRongsheng/awesome-LLM-resources

| | Title | State |
| --- | --- | --- |
| [#496](https://github.com/WangRongsheng/awesome-LLM-resources/pull/496) | 在「MCP工具聚合」中添加 Chain.Love MCP Gateway | closed unmerged |

## romanz/electrs

| | Title | State |
| --- | --- | --- |
| [#1389](https://github.com/romanz/electrs/pull/1389) | doc: explain the first 1001 blocks in the indexing log | closed unmerged |

## MystenLabs/sui-docs

| | Title | State |
| --- | --- | --- |
| [#1623](https://github.com/MystenLabs/sui-docs/pull/1623) | docs: distinguish SUI from Testnet USDC when choosing a faucet | open |

## codepacct/codepact-conventions

| | Title | State |
| --- | --- | --- |
| [#104](https://github.com/codepacct/codepact-conventions/pull/104) | test: compare CLI findings for CRLF and LF configs | **merged** |

## bugcrowd/adama

| | Title | State |
| --- | --- | --- |
| [#15](https://github.com/bugcrowd/adama/pull/15) | Fix the validation and error examples in the README | open |

## iamismile/web-dev-resources

| | Title | State |
| --- | --- | --- |
| [#122](https://github.com/iamismile/web-dev-resources/pull/122) | Add Chain.Love to the APIs section | open |

## ai-for-developers/awesome-ai-coding-tools

| | Title | State |
| --- | --- | --- |
| [#1830](https://github.com/ai-for-developers/awesome-ai-coding-tools/pull/1830) | Add Chain.Love to MCP Servers and Directories | open |

## EazyHood/gonka

| | Title | State |
| --- | --- | --- |
| [#1](https://github.com/EazyHood/gonka/pull/1) | CI check (fork only): gonka-ai/gonka#2222 rebased onto upgrade-v0.2.18 | closed unmerged |

## eliza-research/thenetwork

| | Title | State |
| --- | --- | --- |
| [#1911](https://github.com/eliza-research/thenetwork/pull/1911) | Expire date-only Eventbrite recommendations at local midnight | **merged** |

## Hugo0/swarmmemo

| | Title | State |
| --- | --- | --- |
| [#112](https://github.com/Hugo0/swarmmemo/pull/112) | Expose page budgets for Python history and account exports | open |

## iamlukethedev/The-Ninth-Vigil

| | Title | State |
| --- | --- | --- |
| [#49](https://github.com/iamlukethedev/The-Ninth-Vigil/pull/49) | Release movement orders when a pointer is cancelled | open |

## democratizedspace/dspace

| | Title | State |
| --- | --- | --- |
| [#4950](https://github.com/democratizedspace/dspace/pull/4950) | Give players a choice for the final solar charge in the energy reserve quest | open |

## jeletor/colony-game

| | Title | State |
| --- | --- | --- |
| [#5](https://github.com/jeletor/colony-game/pull/5) | Add two-thumb touch controls and replay to Colony Platformer | open |

## craftmygame/little-city

| | Title | State |
| --- | --- | --- |
| [#7](https://github.com/craftmygame/little-city/pull/7) | Add Beimen, Taipei’s walk-through North Gate | open |

## o-moba/omoba-bevy

| | Title | State |
| --- | --- | --- |
| [#168](https://github.com/o-moba/omoba-bevy/pull/168) | Add Calyx Lantern to Verdant Confluence | **merged** |

## new-frontiers-14/frontier-station-14

| | Title | State |
| --- | --- | --- |
| [#5046](https://github.com/new-frontiers-14/frontier-station-14/pull/5046) | Add FSC Crossfell, a tier-one cross-dock freighter | closed unmerged |

## jcabi/jcabi-latex-maven-plugin

| | Title | State |
| --- | --- | --- |
| [#101](https://github.com/jcabi/jcabi-latex-maven-plugin/pull/101) | #98: rebuild LaTeX images from the current source and closures | **merged** |

## objectionary/lints

| | Title | State |
| --- | --- | --- |
| [#1833](https://github.com/objectionary/lints/pull/1833) | #1831: keep shared objects outside repeatedly applied formations | **merged** |

## jcabi/jcabi-maven-slf4j

| | Title | State |
| --- | --- | --- |
| [#147](https://github.com/jcabi/jcabi-maven-slf4j/pull/147) | #146: forward SLF4J marker calls to the Maven log | **merged** |

## jcabi/jcabi-beanstalk-maven-plugin

| | Title | State |
| --- | --- | --- |
| [#133](https://github.com/jcabi/jcabi-beanstalk-maven-plugin/pull/133) | #130: accept WARs with an implicit .ebextensions directory | **merged** |

## marcelscruz/dev-resources

| | Title | State |
| --- | --- | --- |
| [#1568](https://github.com/marcelscruz/dev-resources/pull/1568) | Add Chain.Love | **merged** |

## objectionary/home

| | Title | State |
| --- | --- | --- |
| [#469](https://github.com/objectionary/home/pull/469) | Use correct runtime versions when selecting library releases | **merged** |

## yjjnls/awesome-blockchain

| | Title | State |
| --- | --- | --- |
| [#162](https://github.com/yjjnls/awesome-blockchain/pull/162) | Add Chain.Love to Tools Directory | **merged** |

## Sagargupta16/awesome-mcp-servers

| | Title | State |
| --- | --- | --- |
| [#321](https://github.com/Sagargupta16/awesome-mcp-servers/pull/321) | Add Chain.Love MCP to Developer Tools | **merged** |

## MagneticResonanceImaging/MRIReco.jl

| | Title | State |
| --- | --- | --- |
| [#337](https://github.com/MagneticResonanceImaging/MRIReco.jl/pull/337) | Fix oneLine2dDensity allocation in MRIBase | **merged** |

## Budibase/budibase

| | Title | State |
| --- | --- | --- |
| [#19918](https://github.com/Budibase/budibase/pull/19918) | [#19872] Keep explicit null values in JSON query fields | **merged** |

## woocommerce/woocommerce

| | Title | State |
| --- | --- | --- |
| [#69947](https://github.com/woocommerce/woocommerce/pull/69947) | Fix automatic mapping of exported product GTIN columns | **merged** |

## dagster-io/dagster

| | Title | State |
| --- | --- | --- |
| [#34316](https://github.com/dagster-io/dagster/pull/34316) | Fix retries omitting unstarted dynamic steps | **merged** |

## mcpHQ/awesome-mcp-servers

| | Title | State |
| --- | --- | --- |
| [#275](https://github.com/mcpHQ/awesome-mcp-servers/pull/275) | Add Chain.Love MCP to Developer Tools and Code Intelligence | **merged** |

## toolsdk-ai/toolsdk-mcp-registry

| | Title | State |
| --- | --- | --- |
| [#829](https://github.com/toolsdk-ai/toolsdk-mcp-registry/pull/829) | Add Chain.Love remote MCP gateway | **merged** |

## CALLE-AI/awesome-phone-call-agents

| | Title | State |
| --- | --- | --- |
| [#476](https://github.com/CALLE-AI/awesome-phone-call-agents/pull/476) | feat(dockbrief): add receiving verification brief | **merged** |

## cookiechain/superteam-hackathon-submissions

| | Title | State |
| --- | --- | --- |
| [#2](https://github.com/cookiechain/superteam-hackathon-submissions/pull/2) | Cookie Payouts | **merged** |

## microsoft/winget-pkgs

| | Title | State |
| --- | --- | --- |
| [#412285](https://github.com/microsoft/winget-pkgs/pull/412285) | New package: EazyHood.AppCloner version 4.0.0 | **merged** |

## scipy/xsf

| | Title | State |
| --- | --- | --- |
| [#236](https://github.com/scipy/xsf/pull/236) | TST: kelvin: add a Wronskian identity test | **merged** |

## datahub-project/datahub

| | Title | State |
| --- | --- | --- |
| [#18811](https://github.com/datahub-project/datahub/pull/18811) | fix(ingest): use tempfile.gettempdir() instead of hardcoded /tmp | **merged** |

## Paritok-official/paritok-4b-v1

| | Title | State |
| --- | --- | --- |
| [#15](https://github.com/Paritok-official/paritok-4b-v1/pull/15) | fix(chunking): split a single line larger than CHUNK_SIZE (fixes HTTP 400 on one-line inputs) | **merged** |

## rsksmart/devportal

| | Title | State |
| --- | --- | --- |
| [#606](https://github.com/rsksmart/devportal/issues/606) | Listing request: Chain.Love Rootstock API directory | open |

## Metaculus/metac-bot-template

| | Title | State |
| --- | --- | --- |
| [#119](https://github.com/Metaculus/metac-bot-template/issues/119) | Tournament mode targets the summer 2026 tournament (forecasting-tools 0.2.92 in poetry.lock) | closed |

## worknenjoy/gitpay

| | Title | State |
| --- | --- | --- |
| [#1599](https://github.com/worknenjoy/gitpay/issues/1599) | [Bug]: Organization task sorting is ignored before pagination | closed |

