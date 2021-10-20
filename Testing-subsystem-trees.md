So you want to test subsystem trees...

The first stage is to get a normal `nanorc` up and running, instructions are at [this link](https://dune-daq-sw.readthedocs.io/en/latest/packages/minidaqapp/InstructionsForCasualUsers/).

To do something interesting, we need at least 2 different configurations, let's go for 2 listrev application and the minidaqapp (the last one of which you should already have if you have followed step #8 of the link above).

```
> cd <workdir>/sourcecode
> git clone https://github.com/DUNE-DAQ/listrev.git -b develop
> cd listrev/python/listrev/nanorc/
> python twolr_gen.py listrev_2_conf
> mv listrev_2_conf /in/the/same/directory/as/mdapp_fake # from earlier steps
```
[Listrev read the docs](https://dune-daq-sw.readthedocs.io/en/latest/packages/listrev/) seems a bit outdated to run these. Let me know if the `python twolr_gen.py` does not work.

Next we need to checkout `nanorc`, let's do that from the top `<workdir>`.

```
> cd <workdir>
> git clone git@github.com:DUNE-DAQ/nanorc.git
> cd nanorc
> git checkout plasorak/subsystem-trees
> pip install -U -e .
```

Let's now create the `top_level.json`.

Open your favourite text editor and enter:
```
{
    "lrevs": {
        "lr1s": {
            "conf-dir":"listrev_2_conf"
        }
    },
    "daq": {
        "conf-dir": "mdapp_fake"
    }
}
```
This should create the tree of the 2 subsytems `/root/lrevs/lr1s/` with your listrev configuration, and `/root/daq` with the minidaqapp.

Now you should make sure you have `listrev_2_conf`, `mdapp_fake` and `top_level.json` in your PWD.

Next issuing `nanorc top_level.json` and subsequently `boot` **WILL NOT** work. That is because all the 2 `ResponseListeners` and `Applications` will use the same ports, we need to change that in the configuration. You can try, nothing too bad will happen, it just won't boot. The simplest configuration is listrev, so let's amend this one.

Let's fire up another time an editor and open `listrev_2_conf/boot.json`. You will need to change to ports of the apps:
```
 1{
 2    "apps": {
 3        "lr0": {
 4            "exec": "daq_application",
 5            "host": "host_lr0",
 6            "port": 3333 -> Change that to 3343 for example
 7        },
 8        "lr1": {
 9            "exec": "daq_application",
10            "host": "host_lr1",
11            "port": 3334 -> Change that to 3344 for example
12        }
13    },
```

All the way at the bottom of this same file you will need to change the port again:
```
53    "response_listener": {
54        "port": 56789 -> Change that to 56790, for example
55    }
```

Now after saving all this, you can execute `nanorc top_level.json`:
 - `boot` will send boot command to everything, and you cannot boot single part of the system
 - `init /` or `init /root` will send init to everything. `init /root/lrevs`  will only initialise the lrevs.
 - Similarly, for `conf`, `pause`, `resume` and `scrap` you _can_ give a path (if you don't it will send the command to all the tree)
 - `start`, `stop`, `terminate` (and `boot` as we have seen it before) can only send commands to the entirety of the tree.

