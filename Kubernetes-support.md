# Kubernetes support

This page describes the functionality which is supported within Kubernetes in v3.00.0.

## Overview

The Kubernetes prototype process manager in `nanorc` knows about three types of DUNE DAQ applications: readout applications, dataflow applications and all other applications. Applications are booted in the order above, with anti-affinity between readout applications and all other applications (they cannot be started on the same host).   

### Partitions and resource management

Partitions are supported to the same level that they are in the `ssh` version of `nanorc`, that is two instances of `nanorc` may be run concurrently.

The `k8s` version implements a first version of resource management: Felix cards and data storage (?) cannot be claimed by more than one partition. Readout apps start on the hosts specified in the configuration, all other apps have anti-affinity with readout apps, so start on other hosts.

## Known missing functionality

* Data file appears in the `/dunedaq/run` directory of the dataflow pod in the current tests. Working on supporting `/data/*` on host from configuration.

* Image generation doesn't work with `spack` builds. To be fixed very soon.

* It is currently not possible to address more than one Felix card on the same host (not a problem at NP04)

## Testing

Documentation on the k8s test cluster at NP04 is here: https://twiki.cern.ch/twiki/bin/view/CENF/NP04k8s

Current config:

| Node | Purpose/notes  |
--- | --- |
|np04-srv-015|Control plane|
|np04-srv-026|Felix card host|
|np04-srv-016||
|np04-srv-004|Storage|

Testing instructions with nightly builds are here: https://github.com/DUNE-DAQ/pocket/wiki/k8s-with-nightlies-leading-to-v3.0.0

### Tested configurations

* Config: readout=srv-026, trigger, DFO, dataflow, hsi, dqm=localhost (tested on srv-015) 

`daqconf_multiru_gen --image  np04docker.cern.ch/dunedaq-local/pocket-daq-area-cvmfs:N22-05-25-cs8 --host-ru np04-srv-026 --ers-impl cern --opmon-impl cern daq`