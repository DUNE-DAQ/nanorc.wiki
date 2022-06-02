# Kubernetes support

This page describes the functionality which is supported within Kubernetes in v3.00.0.

## Overview

### Partitions and resource management

Partitions are supported to the same level that they are in the `ssh` version of `nanorc`, that is two instances of `nanorc` may be run concurrently. The `k8s` version implements a first version of resource management: Felix cards and data storage (true?) cannot be claimed by more than one partition.

## Known missing functionality

It is currently not possible to address two Felix cards on the same host.

## Tested configurations

Testing instructions with nightly builds are here: https://github.com/DUNE-DAQ/pocket/wiki/k8s-with-nightlies-leading-to-v3.0.0

`daqconf_multiru_gen --image  np04docker.cern.ch/dunedaq-local/pocket-daq-area-cvmfs:N22-05-25-cs8 --host-ru np04-srv-026 --ers-impl cern --opmon-impl cern daq`