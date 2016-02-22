MTT Section (globals)
=====

This section holds "global" values for the entire MTT client run.  There are no modules available for this section; only fields.

Fields
=====

drain_timeout
-----

After the timeout for a command has passed, wait this
many additional seconds to drain all output, and then kill it with
extreme prejiduce.

docommand_pause_file
-----

This ini param will check between execution if specified file exists and if so - mtt will pause next execution till file get removed
(similar to docommand_timeout_notify_file parameter in mtt).

on_kill
-----

This is a way to pass funclet/script/code which will be executed when mtt is killed.

hostfile
-----

If you are not running in a scheduled environment and you
have a fixed hostfile for what nodes you'll be running on, fill in
the absolute pathname to it here.  If you do not have a hostfile,
leave it empty.  Example:

  `hostfile = /home/me/mtt-runs/mtt-hostfile`

This file will be parsed and will automatically set a valid value
for &env_max_np() (it'll count the number of lines in the hostfile,
adding slots/cpu counts if it finds them).  The "hostfile" value is
ignored if you are running in a recognized scheduled environment.

hostlist
-----

If you would rather list the hosts individually on the
mpirun command line, list hosts here delimited by whitespace (if you
have a hostfile listed above, this value will be ignored!).  Hosts
can optionally be suffixed with ":num", where "num" is an integer
indicating how many processes may be started on that machine (if not
specified, ":1" is assumed).  The sum of all of these values is used
for &env_max_np() at run time.  Example (4 uniprocessors):

  `hostlist = node1 node2 node3 node4`

Another example (4 2-way SMPs):

  `hostlist = node1:2 node2:2 node3:2 node4:2`

The "hostlist" value is ignored if you are running in a scheduled
environment or if you have specified a hostfile.

max_np
-----

If you are running in a scheduled environment and want to
override the scheduler and set the maximum number of processes
returned by &env_max_procs(), you can fill in an integer here.

textwrap
-----

Output display preference; the default width at which MTT
output will wrap.

trial
-----

OMPI Core: Whether this invocation of the client is a test of the
client setup itself.  Specifically, this value should be set to true
(1) if you are testing your MTT client and/or INI file and do not
want the results included in normal reporting in the MTT central
results database.  Results submitted in "trial" mode are not
viewable (by default) on the central database, and are automatically
deleted from the database after a short time period (e.g., a week).
Setting this value to 1 is exactly equivalent to passing "--trial"
on the MTT client command line.  However, any value specified here
in this INI file will override the "--trial" setting on the command
line (i.e., if you set "trial = 0" here in the INI file, that will
override and cancel the effect of "--trial" on the command line).

force
-----

Instructs MTT to redo the following steps that it would normally *not* do
based on cached metadata from previous MTT invocations:
 * MPI get - MPI source code retrieval
 * MPI install - `configure` and `make`
 * Test get - test source code retrieval
 * Test build - `configure` and `make`
 * Test run - `mpirun` commands

Equivalent to MTT `--force` option.

scratch
-----

Pointer to a location for MTT to store retrieved source
code, built binaries, and cached metadata. Equivalent to the
MTT `--scratch` option.

funclet_files
-----

Path to *private* `.pm` funclet files. Funclet files must
be written in perl, and must include the following line:
```perl
package MTT::Values::Functions::YourPackageName;
```
Subroutines in `YourPackageName.pm` will be accessed in the INI
file in the following fashion:
```
foo = &YourPackageName::bar()
```
Proxies
-----

MTT uses proxies set by the below parameters for a variety
of tasks such as retrieving source code and submitting
results to the MTTDatabase.

### http_proxy

Comma-delimited list of HTTP proxy servers.

### https_proxy

Comma-delimited list of HTTPS proxy servers.

### ftp_proxy

Comma-delimited list of FTP proxy servers.

### proxies

Comma-delimited list of proxy servers.

MTTDatabase Parameters
-----

The below fields are stored in the MTTDatabase. If they are
not defined by the user in the INI file, MTT will fill them
in using the listed default.

### os_version

Defaults to `whatami -r` (see the [whatami](https://svn.mcs.anl.gov/repos/whatami/) SVN repository).

### platform_type

Defaults to `whatami -t` (see the [whatami](https://svn.mcs.anl.gov/repos/whatami/) SVN repository).

### platform_hardware

Defaults to `whatami -m` (see the [whatami](https://svn.mcs.anl.gov/repos/whatami/) SVN repository).

### os_name

Defaults to `whatami -r` (see the [whatami](https://svn.mcs.anl.gov/repos/whatami/) SVN repository).

### local_username

Defaults to `$USER`.

### description

Defaults to "".

terminate_files
-----

During the course of an MTT run, the existence of any files
listed in `terminate_files` will force MTT to halt and
submit results using any specified Reporters. Defaults to
`$HOME/mtt-stop` and `&scratch_root()/mtt-stop`.

log_file
-----

Direct all MTT messages to `log_file` (as well as STDOUT).

logfile
-----

Alias for `log_file`.

min_disk_free
-----

To ensure that MTT doesn't fill up your disk, you can
tell MTT to stop when disk space gets too low.  You can specify a
raw number of bytes or a percentage of overall disk space.  For
example (default value is "5%"):
```
# stop when there's less than 5% disk free
min_disk_free = 5%
# stop when there's less than 500,000 bytes free
min_disk_free = 500000
```
min_disk_free_wait
-----

When MTT detects a low-disk situation, it can wait a
little while before reporting whatever results it has accumulated
and exiting.  The min_disk_free_wait field specifies a number of
minutes to wait for there to be enough disk space to be free.  If
there is still not enough disk space at the end of that time, MTT
will report accumulated results and quit.
```
min_disk_free_wait = 60
```
break_threshold_timeout_and_fail
-----

Stop test execution if threshold for failed/timed-out tests is reached.
The threshold should be specified as percentage, for example:
```
break_threshold_timeout_and_fail = 10%
```
save_intermediate_report
-----

Generate html tests report after each test execution or at the end only.
Useful when mtt hang due to OOM or other system related problems.
```
save_intermediate_report=1
```
shuffle_tests
-----
```
it can be assigned a comma separated list of allowed values: sections, tests, execs, nps, args, all.

Notations:
    sections - shuffle test_run sections found in mtt
    tests - shuffle test executables if any (we have single executable per test_run)
    execs - shuffle exec command line present in main [MTT] section
    nps - shuffle runs with different nps
    args - shuffle executable arguments
    all - enable all the above.
```

per_test_timeout_global_override
-----

Value is time, it is global override for "Test run" timeout 