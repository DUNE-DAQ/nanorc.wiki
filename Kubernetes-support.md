# Kubernetes support

This page describes the functionality which is supported within Kubernetes in v3.00.0.

## Overview

The Kubernetes prototype process manager in `nanorc` knows about three types of DUNE DAQ applications: readout applications, dataflow applications and other applications. Applications are booted in the order above, with anti-affinity between readout applications and all other applications (they cannot be started on the same host).

Applications are run in `pods` with a restart policy of never, so failing applications are not restarted.

`nanorc` makes use of a set of `microservices` either outside the k8s cluster or inside, in addition to the other services running on the NP04 cluster.

### Partitions and resource management

Partitions are supported to the same level that they are in the ssh process manager version of `nanorc`, that is two or more instances of `nanorc` may be run concurrently.

The `k8s` version implements a first version of resource management: Felix cards and data storage (?) cannot be claimed by more than one partition. Readout apps start on the hosts specified in the configuration, all other apps have anti-affinity with readout apps, so start on other hosts.

### Microservices

The following `nanorc` microservices are supported and can be used inside the k8s cluster or outside.

|Service | Notes |
--- | --- |
|Run Number|Provides the run number from Oracle DB|
|Run Registry|Archives configuration data (zip) and metadata to Oracle/Postgres|
|eLisa|Interface to electronic logbook at CERN|
|Configuration|Interface to MongoDB service to provide configuration|
|Felix Plugin|Registers detected Felix cards with k8s as a custom resource|

### Debugging

In addition to the usual `ERS` and `Opmon` output to access the pod of a corresponding application from the control plane host
```
$ kubectl get pods -n partition-name
NAME        READY   STATUS    RESTARTS   AGE
dataflow0   1/1     Running   0          66s
...
```
where `partition-name` is the name given when starting the test.

To log into the pod which runs the application e.g. dataflow0

```
kubectl exec -n partition-name --stdin --tty dataflow0 -- /bin/bash
```

To get the log, open a new terminal

```sh
$ kubectl logs dataflow0 -n partition-name

```

If the application crashed you can still get the log by adding `--previous` to the end of the command.

## Known missing functionality

* Data files appear in the `/dunedaq/run` directory of the dataflow pod in the current tests. Working on supporting `/data*` on host from configuration.

* Image generation doesn't work with `spack` builds. To be fixed very soon.

* It is currently not possible to address more than one Felix card on the same host (not a problem at NP04)

## Testing

Documentation on the k8s test cluster at NP04 is here: https://twiki.cern.ch/twiki/bin/view/CENF/NP04k8s

Current config:

| Node | Purpose/notes  |
--- | --- |
|np04-srv-015|Control plane| 
|np04-srv-026|Felix card host| 
|np04-srv-029|Felix card host|
|np04-srv-016||
|np04-srv-025||
|np04-srv-004|Storage|

Testing instructions with nightly builds are here: https://github.com/DUNE-DAQ/pocket/wiki/k8s-with-nightlies-leading-to-v3.0.0
Post v3, you can follow: https://github.com/DUNE-DAQ/pocket/wiki/K8s-for-DAQ-Apps

### Tested configurations

* Config: readout=srv-026, trigger, DFO, dataflow, hsi, dqm=localhost (tested on srv-015) 

`daqconf_multiru_gen --image  np04docker.cern.ch/dunedaq-local/pocket-daq-area-cvmfs:N22-05-25-cs8 --host-ru np04-srv-026 --ers-impl cern --opmon-impl cern daq`