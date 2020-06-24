Welcome to the afv1_example wiki!

23-Jun-2020, KAB:  Draft of App Fwk v1 user example introduction

Draft, Draft, Draft

### Introduction

### Cookbook Steps

(need to switch tenses)

* Created a new directory on lxplus.cern.ch (since it has access to necessary UPS products in CVMFS)
  * you could of course work on a different computer; the necessary CVMFS product area is /cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products; more details [here](https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running#if-you-have-access-to-cvmfs-ups-product-areas) )
* 'cd'-ed into that directory and ran the following three commands (which were taken from the [Compiling and Running](https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running#if-you-have-access-to-cvmfs-ups-product-areas) page)
  * curl -O https://raw.githubusercontent.com/DUNE-DAQ/daq-buildtools/develop/bin/quick-start.sh
  * chmod +x quick-start.sh
  * ./quick-start.sh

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

