# nanorc Wiki

## How to run/test Web GUI
### Introduction
First you need to set up nanorc (see `https://github.com/DUNE-DAQ/nanorc` readme)

Once you are able to run `nanorc` checkout the branch `plasorak/web_and_rest_nanorc`.

Don't forget to `pip install .` inside the nanorc folder!

To run the REST and Web GUI run the command `nanowebrc`. In theory and if you are running nanorc on your computer only the `nanowebrc` and name of your generated configuration should be sufficient.

#### If you are using proxy
However, if you are using ssh tunnel, SOCKS or any other proxy, you need to specify few other things. Fortunately, there are parameters to do that.
* make Flask backend available for all interfaces by adding parameter `--webui-host 0.0.0.0` (alternatively choose IP of one desired)
* tell your browser where to find REST endpoints by adding parameter `--rest-host 127.0.0.1` (in case of using proxy to localhost)
* final command should look like `nanowebrc <name_of_config> --webui-host 0.0.0.0 --rest-host 127.0.0.1`
### How to access Web GUI
Default port for GUI is 5002
Simply accessing the server (or localhost) on port 5002 should display the GUI `http://localhost:5002/`

### Example of correct output of the console

```
>  nanowebrc listrev --webui-host 0.0.0.0 --rest-host 127.0.0.1
╭──────────────────────────────────────────────────────────────────────────╮
│                              Shonky NanoRC                               │
│  This is an admittedly shonky nano RC to control DUNE-DAQ applications.  │
│    Give it a command and it will do your biddings,                       │
│    but trust it and it will betray you!                                  │
│  Use it with care, user!                                                 │
╰──────────────────────────────────────────────────────────────────────────╯
[13:11:09] Spawning REST API                                                                          __main_web__.py:63
FSM available states: ['none', 'booted', 'initialised', 'configured', 'running', 'paused', 'error']
FSM available transitions: {'boot', 'scrap', 'conf', 'stop', 'init', 'terminate', 'resume', 'pause', 'start'}
[13:11:09] INFO     Using filelogbook                                                                         core.py:64
Running on the apparatus listrev:
           Starting up RESTAPI on 127.0.0.1:5001                                                      __main_web__.py:81
           Started RESTAPI                                                                            __main_web__.py:86
           Starting up Web UI on 0.0.0.0:5002                                                        __main_web__.py:101
           Started Web UI                                                                            __main_web__.py:106
```
### Brief instructions
Web GUI (better name should be made up) should provide the same functionality as CLI. 
* Click on the state buttons to control FSM. 
* Browse nodes via tree view on the left.
* Try to break it
* When you break it, please, email to zbynek.kral@cern.ch
* How should it look like:
![](https://github.com/DUNE-DAQ/nanorc/blob/plasorak/web_and_rest_nanorc/docs/WebGUIscreen.png)
### Known issues
* Control elements don't load - only once in twenty or so loads. Unknown reason. Solution: reload
* Button is not responding on the click. Unknown reason. Solution: click again
* Interface resets on reload. Sessions with cookies are not implemented yet. Solution: don't reload unless you need to
* Temporary use of 1s ajax call for status multiplicates occurrence of the issues