## Dependencies

This project currently requires: 
1. clang >= 9.0
2. LLVM >= 9.0 (also tested on 6.0)
3. [dg](https://github.com/mchalupa/dg)

## Building the Project

First, clone this repository:  
```bash
git clone --recursive https://github.com/RiS3-Lab/aloja.git
```

In the `dg` directory, run:  
```bash
mkdir build ; cd build ; cmake -DLLVM_SRC_PATH=/usr/lib/llvm-10 -DLLVM_BUILD_PATH=/usr/lib/llvm-10/build -DLLVM_DIR=/usr/lib/llvm-10/build/share/llvm/cmake .. ; cmake --build .
```

Once `dg` is built, go to the `tools`directory:  
```bash
cd tools
```

Now, you should have all the binaries from `dg` that we require. We will primarily be using `llvm-slicer` to perform static slicing of the LLVM bitcode.

## Preparing the Bitcode

Using Mosquitto as our example, build the project from the `feature.llvm-output` branch by simply running:  
```bash
make binary -j
```

Generically, we can run:  
```bash
clang -g -c -emit-llvm foo.bc
```

To test this approach, let's target the file `lib/libmosquitto.so.1` (if compiled correctly, this will be in LLVM IR)

## Using the Slicer

Either go back to the `build/tools` dir in `dg`, or just call those binaries however you like.

To use the slicer, run the following:  
```bash
./llvm-slicer -c [criterion] --entry=[entrypoint] --forward [bitcode file]
```

For example,  
```bash
./llvm-slicer -c handle__packet --entry=mosquitto_loop_read --forward libmosquitto.so.1
```

This should result in the following output:  
```bash
[llvm-slicer] CPU time of pointer analysis: 1.202890e-01 s
[llvm-slicer] CPU time of reaching definitions analysis: 9.395928e+01 s
[llvm-slicer] CPU time of control dependence analysis: 7.412000e-03 s
[llvm-slicer] Finding dependent nodes took 0 sec 13 ms
[llvm-slicer] Slicing dependence graph took 0 sec 14 ms
[llvm-slicer] Sliced away 1173 from 4516 nodes in DG
[llvm-slicer] saving sliced module to: libmosquitto.so.1.sliced
```

Here, the criterion could be `handle__packet`, for example. and the entrypoint could be `mosquitto_loop_read` (this needs to be specified if slicing a library because the slicer defaults to the entrypoint `main`. 

### Fully-linked Mosquitto Example

Because we also have some example bitcode files that linked together the whole project into one, the parameters for slicing those may differ.
A simple example to get started looking at these results is:  

```bash
./llvm-slicer -c handle__packet --entry=packet__read mosquitto_fully_linked.bc
```

Note that this one will take significantly longer to run as it is slicing the entirety of the project from one file. 

## Analyzing the Output

A simply visualization for comparing the sliced/non-sliced dependence graph generated above is to use `opt`.

For example, running:  
```bash
opt --dot-callgraph [bitcode file]
```

or:  
```bash
opt --dot-cfg [bitcode file]
```

Will produce DOT graphs showing the whole callgraph, and the CFGs of each function, respectively. 