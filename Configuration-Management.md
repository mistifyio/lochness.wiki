Lochness has several services. These services are ran on the Hypervisors directly.  While each Hypervisor can run each service, an operator may want to select Hypervisors for each service.  "Config management" is used to set up these services on the appropriate Hypervisors.

Some Assumptions:
- Every Hypervisor runs the Agent.
- All the needed binaries are part of the Mistify OS build

Each Hypervisor in the config store (etcd, currently) has a "services" tree that simply has the service name as the key and a "bool" as the value.  Services that should run on the hypervisor are "true."

