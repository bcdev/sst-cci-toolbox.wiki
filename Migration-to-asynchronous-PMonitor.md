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


