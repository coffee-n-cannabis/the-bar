# The second review, for risky changes

A change gets this review when it touches any of:

- sign-in, sessions, permissions
- mail
- money or anything that stands in for it
- uploads
- an API that belongs to someone else
- production, or a script that runs as root

It is a separate reviewer from the first, reading it cold, looking at security and nothing else.

## What they are asked

- What can someone outside make this code do? Follow every value that arrives from outside until it stops moving.
- What happens when it fails halfway? A step that dies in the middle should leave things as they were, or say loudly that it did not.
- What does it run as, and what can that account reach?
- What leaves the machine: to which hosts, carrying what?
- Does anything private end up in a log, an error message, a URL or a commit?
- Can two requests at once do what one request cannot?
- If this is ever undone, what is the way back, and has it been rehearsed?

## The rule on severity

Medium or above blocks the change until it is fixed and the fix has been read by the reviewer who found the problem. That includes the Mediums that feel like paperwork.
