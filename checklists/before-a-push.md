# Before a push

Run on the tip of the branch, the way CI runs them. All of them, every push. A step that cannot apply to this change is written down with the reason; silence counts as skipped.

- [ ] The full test suite. The whole thing, with its exit code and its counts in the record.
- [ ] Static analysis.
- [ ] The formatter, in check mode.
- [ ] Spelling.
- [ ] The build.
- [ ] The dependency audits, for every package manager the project uses.
- [ ] A secret scan over what is about to leave the machine.
- [ ] Placeholder and skipped tests counted. The number goes in the record next to the passes.

Then, for the change itself:

- [ ] There is a test that failed on the old code, and its failing output is kept.
- [ ] That test has been seen to fail again with the old code put back, or with a planted fault.
- [ ] The test goes through the path production runs: the real queue, the real scheduler, data the size production has.
- [ ] Someone who did not write the change has read it.

What we report afterwards is what ran and what it printed. "Should pass" is not a result.
