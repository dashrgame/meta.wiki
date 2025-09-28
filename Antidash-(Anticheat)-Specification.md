# AntiDash Specification

**AntiDash** is the inbuilt server-side anticheat for Dashr. It evaluates your runs to determine if your client didn't get your reported time legitimately. Because of the way its built, it has near-zero false positives.

Not all runs are evaluated by AntiDash to save on performance. Any of these requirements will mean that a run will be evaluated:

* Run is in the top 20 for that level
* 1 in 50 chance for any run

A run can also be manually evaluated by a Team Member using the Run Management Console (RMC).