# EBS Overview

* An EBS (Elastic Block Storage) volume is a network drive you can attach to your instances while they run.
* It allows your instances to persist data, even after their termination
* They can only be mounted to one instance at a time (at the CCP level)
* They are bound to a specific availability zone.

# EBS Volume

* It's a network drive (i.e. not a physical drive)
  * Uses the network to communicate the instance, which means there might be a bit of latency
  *