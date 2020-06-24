Welcome to the afv1_example wiki!

23-Jun-2020, KAB:  Draft of App Fwk v1 user example introduction

Draft, Draft, Draft

### Introduction

### Cookbook Steps

* Choose a computer/cluster to work on that has access to `/cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products` (details [here](https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running#if-you-have-access-to-cvmfs-ups-product-areas))
  * that CVMFS area is where several necessary dependent software packages are stored, for now
  * I've used lxplus.cern.ch for my work so far
* Log into that computer/cluster, create a fresh directory to work in, and `cd` into that directory
* Run the following three commands (these were copied from the [Compiling and Running](https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running#if-you-have-access-to-cvmfs-ups-product-areas) guide)
  * `curl -O https://raw.githubusercontent.com/DUNE-DAQ/daq-buildtools/develop/bin/quick-start.sh`
  * `chmod +x quick-start.sh`
  * `./quick-start.sh`
* Build the core packages that *quick-start* installed in your working directory by running 'xyz'
* At this point, the example applications from the core *appfwk* repository are available for you to try.  You can do that using the instructions later on this page.  [add link]

At this point, you could check out the example DAQModule package, build it, and run the the example application, or you could start creating your own package.  These instructions will walk you through doing both.

<details><summary>Reminders about the elements of a DAQ process</summary>

blah blah

</details>



* create your own directory and populate it
  * the basic elements of what you need to create are the following:
    * a top-level CMakeLists.txt file
    * the C++ header and source files for the "modules" that you want to create
    * a JSON file that provides the process-level configuration 
    * [an aside, say 2-4 sentences about DAQModules and Queues]
* and/or
* clone the example package and run its example
  * say a few sentences that describe what is in the example package
  * describe the commands/transitions that are supported in the example
  * describe what is printed out when one runs the sample process in the example package
  * refer to whatever documentation exists on ThreadHelper
  * refer to the existing DAQModule description pages
  * describe the choices made in the example modules regarding how to handle queue push/pop timeouts

### Some Additional Details

* Mention the Style Guide
* Custom Exceptions/ERS Issues
* Logging and Tracing
  * describe how to view the two types of messages; include references for additional information on ERS and TRACE
  * describe how I used the method entry/exit TRACE messages to understand the program flow
  * describe how I used the do_work TRACE messages to debug my initial mistake in the process configuration file
* Mention the additional example(s) in the appfwk repo


Images to include for the example (I definitely need to fix the size!)


[[https://github.com/bieryAtFnal/afv1_example/blob/master/AAA.jpg]]

[[https://github.com/bieryAtFnal/afv1_example/blob/master/BBB.jpg]]

