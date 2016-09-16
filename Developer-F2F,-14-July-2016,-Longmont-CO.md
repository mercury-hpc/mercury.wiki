We will meet at Intel’s Longmont, CO, office for a 1-day meeting to discuss our current Mercury development efforts and to explore areas for collaboration.      

##Travel
If you are traveling to Longmont, fly into the Denver International Airport.   Depending on traffic, Longmont is about an hour northwest of the airport (the E-470 toll road is the fastest route, especially at rush hour).   
Our meeting room is through the southwest entrance of the Intel office:  Intel Corporation, 1921 Corporate Center Circle #3f, Longmont, CO 80501   
There are several hotels nearby.  Intel has a low negotiated rate with the Best Western Plus Plaza Hotel, 1900 Ken Pratt Boulevard, Longmont, CO 80501   
If you are interested in dialing-in, please contact John Carrier for the meeting information.
##Agenda
The meeting will start at 8am MT.  The agenda topics below were collected from emails.  We will refine the agenda after the meeting starts. 
###Morning 
Each organization (Argonne, THG, Intel) will spend 45-60 min describing what they are doing with Mercury, their areas of concern, and their ideas for additional discussion.  
* Argonne ([slides](https://github.com/mercury-hpc/mercury-hpc.github.io/blob/master/assets/2016-07-14_F2F/anl-hg-f2f-2016-07.pdf))
    * What we're using mercury for
    * Concurrency strategy
    * Programming model
    * Current benchmarking methods
    * Walk through some example use-cases

* Intel ([slides](https://github.com/mercury-hpc/mercury-hpc.github.io/blob/master/assets/2016-07-14_F2F/mercury%20discussion%20-%20Jul2016_Liu.pdf))
    * An overview of our current projects that use Mercury
        * I/O Forwarding
        * CPPR
        * DAOS
        * libfabrics NAL and Mercury "self-test"

* HDF Group ([slides](https://github.com/mercury-hpc/mercury-hpc.github.io/blob/master/assets/2016-07-14_F2F/2016-07-14-Intel-meeting_Soumagne.pdf))
    * Mercury for HDF5
    * Mercury layers and recent changes / progress model
    * Mercury development
        * Cancellation
        * Shared memory and progress on multiple NAs
        * Lookup improvements
        * RMA improvements
    * Contributing to mercury
        * Documentation / website / wiki / github
        * Testing infrastructure / Pull requests
        * Future release roadmap
###Afternoon
Discuss open topics raised during the morning, or whatever else the developers want to spend time on.   Topics below arranged in no particular order.
* Argonne
    * Multi-user scenarios
    * Group membership
    * Transport roadmaps (libfabric?)
    * Standardizing benchmarking
    * Leveraging lnet experiences/expertise

* Intel
    * Numa affinity & scaling
        * Abort in-flight RPC/bulk
        * Flow control - limiting #inflight RPCs
        * RPC rate/throughput
        * RPC packing/unpacking (reducing memory access)
    * Group & collective
    * Security Model
    * Independent progress on context
    * Remotely addressable context


Questions? contact john.carrier at intel.com
