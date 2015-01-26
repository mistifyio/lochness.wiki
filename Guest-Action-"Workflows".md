# Introduction

As we began coding various parts of lochness, it became obvious that we needed to write down how the various workflows would actually happen rather than just hacking on code.  This outlines three workflows: guest creation, deletion, and reboot.  Reboot was chosen as it is representative of several other actions - power-off, etc.

This is also a mixture of suggested technical implementations as well.

## Tech stack additions

Just use [beanstalkd](http://kr.github.io/beanstalkd/) rather than trying to implement a queue on top of etcd.  This will avoid any queue implementation bugs from clouding any other inevitiable issues.  For now, just use a single beanstalkd server for lochness.  We can discover/configure it via etcd and ansible as we do other services.  Later, we can build in "resiliency."  Beanstalk is really just used to "wake up" the worker daemons downstream rather than having them loop over the job list looking for things to do.

Also, two additional daemons:
- [loveland](http://en.wikipedia.org/wiki/Loveland_frog) - the "placement daemon". A single instance - protected by a cluster wide lock - is ran.  It only selects hypervisors for new guests (and the metadata shuffling involved).  It does not communicate with agents.
- [dover](http://en.wikipedia.org/wiki/Dover_Demon) - the "worker daemon".  Multiple instances may be ran.  This handles the actual communication with agents and updating of metadata.

A "job" primitive will be added to loch ness.  This allows jobs to be persisted, even after they are "done."  The jobs may have ttl or we may have a "reaper" daemon to remove/archive old jobs.

[dartmoor](http://mostlyghosts.com/the-beast-of-dartmoor-only-a-legend/) is the "guest API" (not the agent) is the HTTP API that end users interact with and it will be the "official" way to view jobs.

# Workflows

## Guest Creation

- End user POSTs to dartmoor
- dartmoor
    * does basic validation
    * adds a "Stub" guest to etcd (ie, no hypervisor or ip - just flavor, etc)
    * creates a Job that references the guest with action of "create"
    * adds a task to the "loveland" beanstalk tube (the task is just the job id)
    * returns job ID to end user

The rest of the workflow is asynchronous.  The end user can request job status via dartmoor.

- loveland
    * reserves the task from the "loveland" tube
    * does validation such as does the job exist, is there a stub guest, etc
    * selects a candidate hypervisor and updates the guest
    * changes the job to the "go-tell-the-hypervisor-to-really-create" action (TODO: what should action be called??)
    * deletes task from the "loveland" tube
    * adds task to the "dover" beanstalk tube

- dover
    * reserves the task from the "dover" tube
    * POSTs to the selected hypervisor
    * changes the job status to "hey-go-check-if-its-done-creating"  action (TODO: what should action be called??)
    * "releases" the task in beanstalk with a delay of 10(?) seconds.  This basically is a shortcut way to re-enqueue the same task/job

The agent is now working on actually creating the guest.

- dover
    * reserves the task from the "dover" tube
    * if of the correct action (from above) it will do a GET to the hypervisor
    * if done, it will change the JOB status to "guest-create-done" and update any metadata about the guest as needed in etcd
    * if not done, it will release the task with a delay. repeat

## Guest DELETE

- dartmoor
    - adds a job to etcd
    - adds a task with delete "action" to worker tube

- dover
    * reserves the task from the "dover" tube
    * gets job from etcd
    * issues DELETE to hypervisor
    * changes the job status to "hey-go-check-if-its-done-deleting"  action
    * "releases" the task in beanstalk with a delay of 10(?) seconds.  This basically is a shortcut way to re-enqueue the same task/job

The agent is now working on actually deleting the guest.

- dover
    * reserves the task from the "dover" tube
    * if of the correct action (from above) it will do a GET to the hypervisor
    * if done, it will change the JOB status to "guest-delete-done" and update any metadata about the guest as needed in etcd
    * if done, free the IP, etc, from the guest and mark as "deleted"
    * if not done, it will release the task with a delay. repeat

XXX: should we remove the guest from etcd or just mark as deleted and prune later?


## Guest Actions
Reboot, power off, start, etc. Can all be handled in the same way.

- dartmoor
    - adds a job to etcd
    - adds a task with appropriate action ("reboot", "power-off", etc) to worker tube

- dover
    * reserves the task from the "dover" tube
    * gets job from etcd
    * issues appropriate action to hypervisor
    * updates job status in etcd
    * deletes task from tube