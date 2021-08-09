## Building the Custom Pass

To build the mutation pass, run the following:  

```bash
mkdir build && cd build
cmake ..
make -j
```

This will create the object: `[insert name here later]`


## Running the Pass

After compiling the mutate pass, we can run it against any LLVM bitcode file. To see how to prepare an LLVM bitcode file, see the instructions [here](Slicing-Workflow#preparing-the-bitcode).

Using `opt` to load the pass plugin:  
```bash
opt -load-pass-plugin ./[lib name here] -passes=mutate -disable-output foo.[ll/bc]
```

The `-disable-output` flag is used to prevent `opt` from printing the output bitcode file to stdout.