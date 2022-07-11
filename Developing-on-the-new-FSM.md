Follow the instructions here: https://github.com/DUNE-DAQ/daqconf/wiki/Instructions-for-setting-up-a-development-software-area

Extra packages to checkout, all of them on the branch `feature/extra_stop_commands`:
 - nanorc
 - appfwk
 - timinglibs
 - trigger
 - daqconf

Package to left to modify (move them on the list above when done):
 - dfmodules (DFO): needs to respond to the `drain_dataflow` command
 - readoutlib and/or readoutmodules: needs to respond to `stop_trigger_sources` command
 - DQM: needs to respond to the `drain_dataflow` command

Please use the same branch name!

FSM diagram:
![The FSM](https://indico.fnal.gov/event/55330/contributions/245900/attachments/156924/205054/DUNE_FSM.drawio.png)