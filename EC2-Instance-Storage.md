# EBS Overview

* An EBS (Elastic Block Storage) volume is a network drive you can attach to your instances while they run.
* It allows your instances to persist data, even after their termination
* They can only be mounted to one instance at a time (at the CCP level)
* They are bound to a specific availability zone.

# EBS Volume

* It's a network drive (i.e. not a physical drive)
  * Uses the network to communicate the instance, which means there might be a bit of latency
  * It can be detached from an EC2 instance and attached to another one quickly

* It's locked to an availability zone (az)
  * To move volumes across you firs have to snapshot it

* Have a provisioned capacity (size in GB, and IoPs)
  * you get billed for all the capacity provisioned
  * you can increase the capacity of the drive over time

* One instance can have multiple EVS volumes

# EBS - Delete on termination attribute

* controls the behavior when an EC2 instance terminates
  * by default the root EBS volume is deleted
  * by default any other attached EBS volume is not deleted

* This can be controlled by the AWS console/AWS CLI
* Use case: preserve root volume when instance is terminated