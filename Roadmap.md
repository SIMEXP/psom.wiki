#summary Milestones of the PSOM project

Some fonts convention :

Normal - plans for future work

_Italics - currently being worked on_

`Fixed width - work is completed`

----
=Milestone 0.1 : Creation of the project=

  # `Create the goole page`
  # `Create the milestones`

----
=Milestone 0.2 : Pipeline structure=

  # `Create a demo of pipeline structure`
  # `Create a description of pipeline structures on the wiki`

----
=Milestone 0.3 : Pipeline initialization=

  # `Describe the content of the log folder`
  # `Implement a pipeline initialization function`

----
=Milestone 0.4 : Running pipelines=

  # `Implement a function to build a dependency graph`
  # `Implement the function to run or restart pipelines`
    * `session mode`
    * `batch mode`
    * `qsub mode`

----
=Milestone 0.5 : Pipeline visualization=
  
  # `Implement a filter to convert the pipeline into a graph`
  # `Implement the pipeline visualization function`
    * `Monitor pipeline execution`
    * `Graph representation`
    * `List of failed jobs`
    * `List of running jobs`
    * `List of finished jobs`
    * `List of unfinished jobs`
    * `Total running time for a list of jobs`
    * `Log file for a list of jobs`

----
=Milestone 0.6 : Pipeline manager =

  # `Create a 'psom_run_pipeline' module, which combines initialization, running and visualization, and adapts to the current state of the pipeline.`

----
=Milestone 0.7 : Pipeline update =

  # `Create a 'restart from' option in the pipeline initialization, which restarts a set of jobs, and all their children.`
  # `Implement a function to compare two arbitrary structures in matlab`
  # `Create an 'update' option, which restarts all jobs whose options have been changed, along with all their children.`

----
=Milestone 0.8 : Documentation=

  # `Write a tutorial in the wiki section.`
  # `Create a demo.`
  
----
=Milestone 0.9 : Multi-platform issues=
  # `Run the tests in Matlab and Linux`
  # `Run the tests in Octave 3.x and Linux`
  # `Run the tests in Matlab and Mac`
  # `Run the tests in Octave 3.x and Mac`
  # `Run the tests in Matlab and Windows`
  # `Run the tests in Octave 3.x and Windows/Cygwin`

----
=Milestone 1.0 :  Testing=
  # `Beta-test by people non committed to the PSOM project under Linux & Matlab`
  # `Beta-test by people non committed to the PSOM project under Linux & Octave`
  # `Beta-test by people non committed to the PSOM project under Mac & Matlab`
  # `Beta-test by people non committed to the PSOM project under Mac & Octave`
  # `Beta-test by people non committed to the PSOM project under Windows & Matlab`
  # `Beta-test by people non committed to the PSOM project under Windows/Cygwin & Octave& ` -> unfortunately, does not work

----
=Milestone 1.X: Garbage collector=
  * Implement a garbage collector separate from the pipeline manager to improve performance

----
=Milestone 1.X: Dynamic pipeline definition=
  * Allow jobs to spawn other jobs while the pipeline is executing.

----
=Milestone 1.X: Interface with SWIFT=
  * Convert a static PSOM pipeline into a script that uses SWIFT.

----
=Milestone 1.X: Improved fault tolerance=
  * Add mechanisms to check when a job is not responding and flag it as failed

----
=Milestone 1.X: Support Condor for execution=
  * _Add a condor mode for execution_
