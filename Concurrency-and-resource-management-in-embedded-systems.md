# Scheduling patterns
## Cyclic execution
Runs in infinite loop, executing one task after the other
Poor response to incoming event
* Time triggered cyclic
## Round robin
Tasks don’t run to completion, but instead run to specific points at which they release control back to the scheduling loop

Drawbacks
*not responsive to urgent events

Use cases
* very simple systems
* Highly safety critical

## Preemptive scheduling
Task states - Waiting, Ready to run, running, blocked
* time-slicing scheduler (also known as time-driven multitasking executive or TDME)
 bn 