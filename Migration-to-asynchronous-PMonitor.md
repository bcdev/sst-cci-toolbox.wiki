### Python environment
* create conda env containing a Python 3.6 (also tested with 2.7) and
  * six

###  BASH Environment
* update bash environment script (e.g. mms_env.sh). New structure is in _environment.sh_. Adapt paths.
  * PM_EXE_DIR: points to the directory where the shell scripts of LSF/PMonitor interface reside. Wil be appended to path
  * PM_PYTHON_EXEC: points to the python executable set up in the previous step

### New files
* copy new files to SW environment
  * pmonitor.py
  * threadpool.py
  * /jasmin/jasmin_job_monitor.py
  * /jasmin/status_codes.py
  * job_status_callback.sh

### Update existing software
* Workflow
  * replace all calls to _wait_for_completion_and_terminate()_ with _wait_for_completion_
  * use alternative construction parameter for PMonitor: _PMonitor(preconditions, usecase, hosts, calls, logdir=log_dir, simulation=simulation, polling="job_status_callback.sh")_

* Start scripts
  * in all _xxx_start.sh_ scripts remove the line that puts the shell process into polling mode: _wait_for_task_jobs_completion $jobname_
  * update the call to submit_job - takes only two cmd-line parameter: _$jobname $command_

* Run scripts
  * Only when using Python processors: update variables defining Python executable and bin directory (PM_PYTHON_EXEC, PM_EXE_DIR) 

* pmstart.sh
  * update - if necessary - the variables defining Python executable and bin directory (PM_PYTHON_EXEC, PM_EXE_DIR)


