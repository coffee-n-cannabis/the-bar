# Review

## What the reviewer is handed

- The change itself: the diff and the files around it. The author's summary stays out of the room until the reviewer has formed a view.
- What the change is for, in two or three sentences.
- What the author ran, labelled as claims to verify.
- What is out of scope, and why.
- A scratch folder of the reviewer's own. A reviewer sharing the author's folder has overwritten the author's tools before.

## What the reviewer does

- Reads the code, and runs what can be run. A finding that rests on "this looks like it might" is a lead until it has a file and line or a command and its output.
- Plants faults of their own where the tests look thin.
- Says what was not checked. That list is as useful as the findings.

## What comes back

One line on top: how many findings are open at Medium or above. Then, for each finding:

- A severity: Critical, High, Medium, Low or Info.
- The file and line.
- What is wrong, and the evidence.
- The smallest fix.

Then "checked and found right" and "not checked".

## After the fixes

- Every finding gets a resolution: fixed, or left as it is with the reason.
- The reviewer who found a problem reads its fix. The author does not close their own findings.
- Low findings go on one follow-up list. They do not get a second round before the change ships.
- The reports are kept word for word, next to the change.
