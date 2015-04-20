# Introduction

This outlines three guest-related workflows: creation, deletion, and reboot.  Reboot was chosen as it is representative of several other actions manipulating an existing guest - power-off, etc.


## Tech stack

The job queue uses [beanstalkd](http://kr.github.io/beanstalkd/) rather than trying to implement a queue on top of etcd. For now, a a single beanstalkd server is used for lochness.  It is discovered/configured via etcd and ansible as other services.  Later, "resiliency" can be added. The queue is used for ordering and easier notification for the worker daemons, though listing and looping over the jobs prefix in etcd would be possible.

Also, two additional daemons:
- [loveland](https://github.com/mistifyio/lochness/tree/master/cmd/loveland) - the "guest placement daemon". A single instance - protected by a cluster wide lock - is ran.  It only selects hypervisors for new guests (and the metadata shuffling involved).  It does not communicate with `mistfy-agent` hypervisors.
- [dover](https://github.com/mistifyio/lochness/tree/master/cmd/dover) - the "worker daemon".  Multiple instances may be ran.  This handles the actual communication with `mistify-agent` hypervisors and updating of metadata.

Tasks in the beanstalks are just IDs for jobs. Jobs are persisted to etcd and remain after completion. Jobs have a TTL of 24 hours.

[waheela](https://github.com/mistifyio/lochness/tree/master/cmd/waheela) is the "guest API" (not the agent), an HTTP API that end users interact with and is the "official" way to view jobs. The command line tool [guest](https://github.com/mistifyio/lochness/tree/master/cmd/guest) can be used for more convenient interaction with waheela.

# Workflows

## Guest Creation
1. End user makes request to `waheela` to create guest with guest data, directly or via `guest`
1. `waheela` processes request
	1. Basic validation of guest data
	1. Creates guest data stub in etcd, without hypervisor or ip specified
	1. Creates a job referencing the guest with an action for hypervisor selection
	1. Adds a task to the creation beanstalk tube
	1. Returns guest object JSON and job ID to user. The rest of the process is asynchronous and the end user can request job status by ID via `guest` / `waheela`.
1. `loveland` processes job
	1. Reserves task from the creation tube
	1. Basic validation on job and guest
	1. Selects hypervisor for guest based on various criteria.
	1. Saves hypervisor selection in guest data
	1. Updates job with an action for creation
	1. Adds a task to the work beanstalk tube
1. `dover` begins processing job
	1. Reserves the task from the work tube
	1. Makes request to the hypervisor's `mistify-agent` to create guest
	1. Updates job with the remote job id (`mistify-agent` has a local job queue), start time, and working status
	1. "Release"/Requeue task in work beanstalk tube.
	
The `mistify-agent` works on actually creating the guest.

1. `dover` monitors job
	1. Reserves task from worker tube
	1. Makes request to hypervisor's `mistify-agent` to check job status
	1. If incomplete:
		1. "Release"/Requeue in work beanstalk tube after brief delay to check again.
	1. If complete/errored:
		1. Update any necessary metadata
		1. Update job with finish time and final status (and error if applicable)
		1. Delete task from beanstalk


## Guest DELETE
1. End user makes request to `waheela` to delete guest, directly or via `guest`
1. `waheela` processes request
	1. Creates a job referencing the guest with an action for guest deletion
	1. Adds a task to the work beanstalk tube
	1. Returns guest object JSON and job ID to user. The rest of the process is asynchronous and the end user can request job status by ID via `guest` / `waheela`.
1. `dover` begins processing job
	1. Reserves the task from the work tube
	1. Makes request to the hypervisor's `mistify-agent` to delete guest
	1. Updates job with the remote job id (`mistify-agent` has a local job queue), start time, and working status
	1. "Release"/Requeue task in work beanstalk tube.
	
The `mistify-agent` works on actually deleting the guest.

1. `dover` monitors job
	1. Reserves task from worker tube
	1. Makes request to hypervisor's `mistify-agent` to check job status
	1. If incomplete:
		1. "Release"/Requeue in work beanstalk tube after brief delay to check again.
	1. If complete/errored:
		1. Remove guest from etcd, free up IP, etc.
		1. Update job with finish time and final status (and error if applicable)
		1. Delete task from beanstalk

## Reboot Guest
Reboot, power off, start, etc. can all be handled in the same way.

1. End user makes request to `waheela` to reboot guest, directly or via `guest`
1. `waheela` processes request
	1. Creates a job referencing the guest with an action for guest reboot
	1. Adds a task to the work beanstalk tube
	1. Returns guest object JSON and job ID to user. The rest of the process is asynchronous and the end user can request job status by ID via `guest` / `waheela`.
1. `dover` begins processing job
	1. Reserves the task from the work tube
	1. Makes request to the hypervisor's `mistify-agent` to reboot guest
	1. Updates job with the remote job id (`mistify-agent` has a local job queue), start time, and working status
	1. "Release"/Requeue task in work beanstalk tube.
	
The `mistify-agent` works on actually rebooting the guest.

1. `dover` monitors job
	1. Reserves task from worker tube
	1. Makes request to hypervisor's `mistify-agent` to check job status
	1. If incomplete:
		1. "Release"/Requeue in work beanstalk tube after brief delay to check again.
	1. If complete/errored:
		1. Update job with finish time and final status (and error if applicable)
		1. Delete task from beanstalk