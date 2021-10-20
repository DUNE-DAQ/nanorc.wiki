So you want to test subsystem trees...

The first stage is to get a normal `nanorc` up and running, instructions are at [this link](https://dune-daq-sw.readthedocs.io/en/latest/packages/minidaqapp/InstructionsForCasualUsers/).

To do something interesting, we need at least 2 different configurations, let's go for 2 listrev application and the minidaqapp (which you should already have if you have followed step #8 of the link above).

```
> cd <workdir>/sourcecode
> git clone https://github.com/DUNE-DAQ/listrev.git -b develop
> cd listrev/python/listrev/nanorc/
> python twolr_gen.py listrev_2_conf 
> mv listrev_2_conf /in/the/same/directory/as/mdapp_fake # from earlier steps
```

Next we need to checkout `nanorc`, let's do that from the top `<workdir>`.

```
> cd <workdir>
> git clone git@github.com:DUNE-DAQ/nanorc.git
> cd nanorc
> git checkout plasorak/subsystem-trees
> pip install -U -e .
```



