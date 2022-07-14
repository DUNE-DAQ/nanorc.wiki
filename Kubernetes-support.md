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

* Data files appear in the `/dataX/pvc-{XXX}` (where `{XXX}` is a long hash) directory. The data files are moved to their corresponding `/dataX` after `terminate`.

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

### Tested configurations

* Config: readout=srv-026, trigger, DFO, dataflow, hsi, dqm=localhost (tested on srv-015) 

`daqconf_multiru_gen --image  np04docker.cern.ch/dunedaq-local/pocket-daq-area-cvmfs:N22-05-25-cs8 --host-ru np04-srv-026 --ers-impl cern --opmon-impl cern daq`

# Walk through to run your app on k8s:

## Getting started
Log on to the np04 cluster and run:
```
mkdir -p $HOME/.kube
cp -i /nfs/home/np04daq/np04-kubernetes/config $HOME/.kube/config
```

### Setup the nightly/release
Following this information at this [link](https://github.com/DUNE-DAQ/daqconf/wiki/Instructions-for-setting-up-a-development-software-area).
For example
```sh
mkdir dunedaq-k8s
cd dunedaq-k8s
source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
setup_dbt latest
dbt-create -c -n N22-06-27 swdir # or a later nightly!
```

### Clone pocket, daqconf and nanorc's k8s
Note that `pocket` and `nanorc` need no be in sourcecode!
```
# cd dunedaq-k8s
source ~np04daq/bin/web_proxy.sh -p
cd swdir/sourcecode
git clone https://github.com/DUNE-DAQ/daqconf.git
# git clone the other repos listed on step 2 of the https://github.com/DUNE-DAQ/daqconf/wiki/Instructions-for-setting-up-a-development-software-area>daqconf instructions
cd ../
dbt-workarea-env
dbt-build
git clone https://github.com/DUNE-DAQ/nanorc.git
cd nanorc
pip install .
cd ../
git clone https://github.com/DUNE-DAQ/pocket.git
```
It is worth mentioning that the `dbt-workarea-env` command will set up spack, which is the DAQ build system. This makes some alterations to a low-level library in `LD_LIBRARY_PATH`, which can cause some utilities like `ssh`, `nano` and `htop` to not work (you would get a segfault when running them). To fix this, run `LD_LIBRARY_PATH=/lib64 [PROGRAM_NAME]`: this will manually reset the path to what it was before spack was set up. However, this should not be required in order to run any of the commands on this page.

### Build a `daq_app` image and distribute it
NOTE: You need to be on `np04-srv-{015,016,026}` for this to work, if you are not, setup the daqenv above from above in the usual way (the first 4 commented out instructions):
```sh
# cd dunedaq-k8s/swdir
# source dbt-env.sh
# dbt-workarea-env
# cd ..
cd pocket/images/daq_application/daq_area_cvmfs/
./build_docker_image username-image-name
```
You should change `username-image-name` to something appropriate containing your username.
If you get an error message that starts with "Got permission denied while trying to connect to the docker daemon socket", then it is likely that your account is not in the docker group (this can be checked with `groups`). You can ask to be added in #np04-sysadmin, on the DUNE slack workspace.

After that, you should be able to see your image:
```sh
docker images
REPOSITORY                 TAG          IMAGE ID       CREATED        SIZE
...
username-image-name        N22-06-27    3e53688480dc   9 hours ago    1.79GB
...
```

Next, login to the local docker image repository (you'll only ever need to do that once):
```sh
docker login np04docker.cern.ch
```
Username is `np04daq` and password is available upon request to Pierre Lasorak or Bonnie King.

You need to then push the image to the NP04 local images repo:
```sh
./harbor_push username-image-name:N22-06-27 # that nightly is obviously the nightly that used earlier to setup your daq area
```

And that's it!
<details>

  <summary>Note: if the instructions after <code>docker login</code> didn't work, you can always do it manually (instructions in the drop down).</summary>

  ```sh
docker save --output username-image-name-N22-06-27.tar username-image-name:N22-06-27
  ```

  That command will create a tar file with the image. Next, you need to `ssh` on `np04-srv-016` and `np04-srv-026` (and `np04-srv-015` if you are not already on it) and `cd` where the tar file is and do:

  ```sh
docker load --input username-image-name-N22-06-27.tar
  ```

  and check that docker images is correct (you can check size, and, I've just realised, the `IMAGE ID`):

  ```sh
docker images
REPOSITORY                 TAG         IMAGE ID       CREATED        SIZE
username-image-name        N22-06-27   3e53688480dc   9 hours ago    1.79GB
...
  ```

</details>

### Generate a configuration
```sh
cd ../../../../ # go back to swdir
mkdir runarea
cd runarea
daqconf_multiru_gen --use-k8s --image np04docker.cern.ch/dunedaq-local/username-image-name:N22-06-27 --output-path raw-data-storage --host-ru np04-srv-026 --ers-impl cern --opmon-impl cern daq
```
If you didn't manage to upload the image on the repository, you should do:
```
daqconf_multiru_gen --use-k8s --image username-image-name:N22-06-27 --output-path raw-data-storage --host-ru np04-srv-026 --ers-impl cern --opmon-impl cern daq
```

In the example above, you should rename `np04docker.cern.ch/dunedaq-local/username-image-name:N22-06-27` or `username-image-name:N22-06-27` to whichever image name you have generated.

### Run nanorc
... **after** unsetting the proxy.
```sh
source ~np04daq/bin/web_proxy.sh -u
nanorc --pm k8s://np04-srv-015:31000 daq partition-name
nanorc> [...]
nanorc> boot
nanorc> init
nanorc> [...]
```


## K8s dashboard, logs and monitoring
### K8s dashboard
Hop on http://np04-srv-015:31001/ (after setting up web SOCKS proxy to `lxplus` if you are not physically at CERN) to check the status of the cluster. Note you will need to select the partition you fed at `boot`. You'll be able to see if the pods are running or not, and where.

### Log on a node
From `np04-srv-015` do:
```
kubectl exec -n partition-name --stdin --tty dataflow0 -- /bin/bash
```
to log on the pod which run the dataflow app. The app runs in `/dunedaq/run` (which is where the data file will be too in this particular example).

### Logs
To get the log, open a new terminal window on `np04-srv-015`, on which k8s is already installed, and do:

```sh
$ kubectl get pods -n partition-name
```

Note: `partition-name` is given as a parameter to the nanorc command.
```sh
$ kubectl get pods -n partition-name
NAME        READY   STATUS    RESTARTS   AGE
dataflow0   1/1     Running   0          66s
...
```
And you can use the pod name with the `kubectl logs` command:
```sh
$ kubectl logs dataflow0 -n partition-name
```

If by any "chance" something terrible happened with your pod and it core dumped for example, the k8s may either try to restart it, or give up. You can still view the stdout/stderr logs by doing:

```sh
$ kubectl logs dataflow0 -n partition-name --previous
```

### Monitoring and Grafana
Go to http://np04-srv-009:3000/ and select your partition on the left.

## Caveat list by decreasing order of importance:
 - labelling/affinity to assign pod: readout app is assigned to the node supplied by daqconf (unless that host is `localhost`); other apps have anti-affinity with readout app, which means they won't run on the same node.

## "Feature" list:
 - For now the output data files will appear on the `/data?/pvc-XXX` during the run, and after the run they are moved in their corresponding `/data` folder.
 - `daq_apps` live in pod (not deployment), with k8s pod restart policy of "Never".
 - mounts `cvmfs` in the pod (`dunedaq` and `dunedaq-development` if the image has a version that resembles nightly, i.e. starts with N).
 - ... Many more to discover...