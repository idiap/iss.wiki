## Headers and included files

The core ISS scripts live in the `bin` directory.  All scripts begin with a copyright notice:
```sh
#!/bin/zsh
#
# Copyright 2010 by Idiap Research Institute, http://www.idiap.ch
#
# See the file COPYING for the licence associated with this software.
#
# Author(s):
#   Phil Garner, October 2010
#
```
Copyright is important; we need to know whether we can change the license.

Then come the ISS headers.  In the simplest case, it's just this:
```sh
this=$0
source $(dirname $0)/config.sh
source $(dirname $0)/grid.sh
```
The first of these loads the global configuration as the name suggests.  The second decides how to run the script in the context of SGE.

## Serial jobs

In this simple case, the script is either run interactively or sent to the grid as a single serial job.

  **If grid engine is enabled, the script is terminated and instead submitted to the grid.**

There is no need to write a distinct script to run on the grid; it's the same one regardless of environment.

## Array jobs

As written above, only one grid job is submitted.  If, however, the variable `array` is set, behaviour is different:
```sh
source $(dirname $0)/config.sh

# Grid
nIter=5
array=( $nJobs $nIter )
source $(dirname $0)/grid.sh
```
`array` is a two element array.  The first element states the number of processes to use, the second specifies the number of iterations.  A minimum of _three_ jobs are submitted.  The variable `gridMode` will be set differently for each:

* `split` is an initialisation stage; a single job is run with `gridMode == split`.
* `array` is the working stage; `nJobs` jobs are submitted as a single SGE array job with
  `gridMode == array`.
* `merge` is a consolidation stage.  Results from the array stage can be merged.  In this case, `gridMode == merge`.

The final two stages are iterated.  That is, if `nIter` is set to more than 1, the array and merge stages are submitted `nIter` times.

Bluntly, the above is built around the behaviour of HTK's `HERest`.

As with serial jobs, array jobs will just drop through and you can choose behaviour depending on the value of `gridMode`.  However, it's easier to define functions:
```sh
source $(dirname $0)/config.sh

function Split
{
    # Split code
}

function Array
{
    # Array code
}

function Merge
{
    # Merge code
}

# Grid
nIter=5
array=( $nJobs $nIter )
source $(dirname $0)/grid.sh
```
The functions will be called in the right order if they exist.  One advantage of using functions is that it allows the emulation described in the next section.

## Interactive jobs

If the environment variable `USE_GE` is set to 0, the scripts will run interactively.  Serial jobs run as you might expect, running as normal scripts.  Array jobs, however, are emulated.  That is, the function `Array()` is run in the background as many times as requested.  In this case, it makes sense to set
`nJobs` to as many processors are on the machine.
```sh
nCPUs=$(cat /proc/cpuinfo | fgrep processor | wc -l)
export N_JOBS=$nCPUs  
```
