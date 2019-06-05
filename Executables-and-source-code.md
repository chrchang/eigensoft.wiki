## All C executables are in the bin/ directory.

## Source code
We have placed source code for all C executables in the src/ directory, for users who wish to modify and recompile our programs.  For example, to recompile the eigenstrat program, type  
"cd src"  
"make eigenstrat"        
"mv eigenstrat ../bin"  

Note that some of our software will only compile if your system has the lapack package installed.  (This package is used to compute eigenvectors.) Some users may need to change "blas-3" to "blas" in the Makefile, depending on how blas and lapack are installed.

If you have trouble compiling and running our code, try compiling and running the pcatoy program in the src directory:  
"cd src"  
"make pcatoy"  
"./pcatoy"  

If you are unable to run the pcatoy program successfully, please contact your system administrator for help, as this is a systems issue which is beyond our scope.  Your system administrator will be able to troubleshoot your systems issue using this trivial program.  [You can also try running the pcatoy program in the bin directory, which we have already compiled.]

## To remake the entire package:  
"cd src"  
"make clobber"  
"make install"  
