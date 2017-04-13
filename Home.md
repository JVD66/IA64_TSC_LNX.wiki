
 IA64_TSC_LNX : A "C" library for x86_64 or IA64 CPU TSC clock feature detection and  rdtsc / rdtscp instruction
                issuing functions for modern Linux kernels. 
                
                Provides:
                  /usr/lib64/libIA64_TSC_LNX.so -> libIA64_TSC_LNX.so.${VERSION}
                  /usr/include/IA64_TSC/{IA64_TSC.h,*.h}        
                  /usr/share/man/man3/IA64_TSC.3
 
   to be used by another new project  :   RT_TS_LNX 

                  A full-featured real-time timestamp & duration value library for C & C++ , 
                  using libIA64_TSC_LNX to replace clock_gettime() / gettimeofday() on x86_64 / IA64, and
                  providing an implementation of latest STL std::clock* & std::time* interfaces.
 
                 Will come with : 

                  o libJNI_RT_LNX_Time.so / JNI_RT_LNX_Time.jar org.chronos.RT_Linux.* Java package 

                  o RT_LNX/Time.pm : A PERL wrapper

                  & it will be a simple exercise for users to construct their own Python / Ruby wrappers.

USERS PLEASE NOTE :    

     THIS PACKAGE IS NOT YET READY .  I am creating the GIT today (2017-04-15) which is my first GitHub project .

     This message will disappear in a few days .

     I would make this GIT private during this period, but I don't want to pay a monthly fee for this.

