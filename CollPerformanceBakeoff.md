Overview
=====

The Open MPI team has decided to use MTT to run a "bakeoff" of collective performance among a variety of different MPI implementations.  This will not only give us a good overall picture of Open MPI's collective performance, it will show us how we stack up against other MPI implementations.  Only Open MPI member organizations may participate in this effort.

 1. We decided on the following benchmarks:
    * SKaMPI: UTK made up a bunch of input files to be used
    * IMB
    * NetPIPE: just to get point-to-point data as well
    * OSU bandwidth, latency, and bi-directional bandwidth: just to get point-to-point data as well
 1. The following MPI implementations will be tested:
    * Open MPI development trunk
    * Open MPI v1.2 nightly tarball
    * Open MPI v1.2 release tarball
    * ClusterTools 7 latest release
    * ClusterTools 6 last release (maybe)
    * MPICH 1.2.7p1
    * MPICH-MX (not yet tested in MTT -- need help from someone)
    * MPICH2 1.0.5p4
    * MVAPICH 0.9.9
    * MVAPICH2 0.9.8p3
    * HP MPI 2.2.5.1b1 (or similar)
    * Intel MPI 3.0
    * Scali MPI ??? (not yet supported in MTT -- need help from QLogic)
    * Cray MPI ??? (not yet supported in MTT -- need help from ORNL)
 1. Here is a list of collectives that we'll be examining:
    * OMPI tuned:
      * Barrier
      * Broadcast
      * Reduce
      * Allreduce
      * Alltoall
      * Allgather
      * Allgatherv
      * Gather
      * Reduce_scatter
      * Scatter
    * OMPI basic:
       * Gatherv
       * Scatterv
       * Scan
       * External scan
       * Alltoallv
       * Alltoallw
 1. Planned system coverage (1ppn is preferred, but N-ppn is also ok).
    * Sun: SKaMPI, IMB, OMPI, Solaris (64 nodes, 2ppn), Ethernet
    * UTK: 2 x 64node 4ppn , Myrinet MX, 32 node GigE, we can run Open MPI, MPICH-MX, MPICH-2,  SKaMPI and NBC
    * Mellanox:  All tests with Open MPI, MPICH, MVAPICh-2, HPMPI, IB, 32 nodes 4ppn.
    * LLNL: cannot commit to anything right now
    * Qlogic:  all tests, 8 x 4, Open MPI, MVAPICH, HP MPI, Scali
    * UH: SKaMPI benchmark, 24 node, 2ppn IB, Open MPI, MPICH2, MVAPICH2
    * IU: All benchmarks,
       * up to 512 x 4 (more likely 60 nodes) Open MPI, MPICH-MX (Myrinet 2000)
       * up to 128 x 4 (odin with IB, only if we do not have another IB system)?
    * IBM: All bemchmarks
       * 4 x 4 PPC64, 12 x IB, Open MPI, MVAPICH
       * 64 ppc for shared memory testing (eventually)
    * LANL: up to 256 nodes, 2ppn, Open MPI, IB
    * SNL: all benchmarks, 1000, 3300 processes, Open MPI, MPICH1, MPICH, Cray MPI
    * ORNL: all benchmarks, up to 8000 processes, Open MPI, Cray MPI
    * Cisco: all tests, all OMPI, HPMPI, Intel MPI, MVAPICH*, MPICH*, 35 x 4, 128 x 4, IB and Ethernet
 1. What is the data we want to collect?
    * **NOTE:** Results need to come with complete description of system configuration
    * Processor counts: 8, 16, 32, 48, 64, 90, 128, 195, 256, 512, 759, 1024, 1501, 2048, 3300, 4096, 6000, 8192
    * Message size (in bytes):
      * Bcast:  4B, 16B, 32B, 512B, 1024B, 2048B, 100KB, 1MB, 4MB (MPI_BYTE)
      * Reduce, Allreduce, Scan, Exscan: 4B, 16B, 32B, 512B, 1024B, 2048B, 100KB, 1MB, 4MB, MPI_SUM, MPI_INT
      * Reduce_scatter: 2 MPI_SHORT + reduction values
      * Alltoall(v/w), Allgather(v), Gather(v), Scatter(v): 4B, 16B, 32B, 512B, 1024B, 2048B, 100KB
 1. What values do we want back?
    * average per invocation, min, max, std deviation

How to run
=====

 1. Follow the same procedure outlines in the [[OMPITesting]] wiki page, except:
    * Use this SVN checkout URL: https://svn.open-mpi.org/svn/mtt/branches/collective-bakeoff
    * Use this file as a template for your configuration file: [source: /branches/collective-bakeoff/samples/ompi-core-perf-testing.ini](https://github.com/jsquyres/mtt-test/blob/master//branches/collective-bakeoff/samples/ompi-core-perf-testing.ini)
 1. You will **definitely** need to edit the template INI file for your site.  At a minimum:
    * Trim out the MPI get/install sections that you won't be using.
    * Adjust the MPI details sections for your resource manager / local environment.  The template file was developed with SLURM; some guesses were made for non-SLURM environments, but they're really only [untested] guesses.
    * **VERY IMPORTANT:** While you are testing your INI file configuration, please run in "trial" mode and set the description to be "[testbake]" (without the quotes).  This will keep our database "clean" so that we can distinguish configuration testing results and real results.  Once you have a configuration that works on your site, run "clean" results without "trial" mode and with a description set to "[2007 collective performance bakeoff]" (without the quotes)
  1. Run all the test sections:
    * NetPIPE
    * OSU benchmarks
    * SKaMPI
    * IMB
  1. You can find your results in the normal MTT web reporter (http://www.open-mpi.org/mtt/).  Click on the "advanced" link and specify "testbake" or "bakeoff" in the description field to narrow your searches to *only* find these bakeoff results (i.e., exclude the nightly regresssion/performance testing results).  Ensure to enter the timeframe in the search field in which your results were run.
