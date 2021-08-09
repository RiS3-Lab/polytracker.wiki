In this page, we will show different mutation strategies we implemented and justification for why they work.

## Common Properties

* Generalizable: the mutation should be able to delivered to different applications.

* Combinable: different mutations should be able to be combined and done on the same application.

* Effective: the mutation should be effective and make an attack ineffective or hard to be effective.

* Without breaking the application: the mutation should not break any functionalities of the original application.

* Without introducing new vulnerabilities: the mutation should not introduce any new vulnerabilities into the application.

* Automatable: the mutation should be able to be implemented as a highly automated tool.

## Change Given Struct Field

### Description

The main idea of changing existed static field is: the user, who have some knowledge about the application, provides a field having static value that will be used for mutation operations. Our code will inject an extra new field into the same struct, this field will be used later for changing existed-field value in the client side and verifying changed value in the server side, we call this field as key value. In the client side, our script will inject code to do some mathematical manipulations on the chosen static field using key value after the constructor functions finish the operations on it. Then, in the server side, our script will inject code to verify the changed static-field value before the parser functions start to parse it. If we can get correct key value, we will reverse the manipulations we did before and pass the reversed value to the parser functions, if not, we'll directly drop this packet. The key point of this mutation is key value. In order to make the mutation dynamic and make it harder for an attacker to reverse our mutation, we set a set of key values and use packet payload size as a signal to dynamically choose different key value. By doing this, we can have a different key value for each packet while keeping sync between client and server.

We take LLVM IR as an input and write our own Python scripts to do the mutation. Our scripts mainly contain two parts, the one is designed for the client, the other one is designed for the server. There is one parameter we need the user to provide, the static field. By taking the field name and the function name (we can get from the constructor → parser mapping or the user) as inputs, our scripts will automatically find the proper location and do the IR-level instructions injection.

### Justification

* In the client side, we modify the field after the client finishes its last manipulation on this field, there is no more changes on this field, which means our changes can be remained until we reverse the changes in the broker. In the broker side, we verify this field, if it passes, we reverse it to the original value at the beginning of the function used to handle this field, where is before the first place the broker manipulate/parse this field. By choosing these two places, we can maintain the consistence of given field's original value between client and broker without breaking the application.

* Since we choose a given struct member, thus any changes on this field can be written into the final packet without our additional work. This work will be done by the application itself, which means our changes can be transferred from client to broker. This can make sure our mutation can be properly transferred from client to broker, keep mutation effectiveness.

* By changing a given struct member and verifying it, we add an extra layer of logic, change the CFG of target application, and make an attack ineffective if it uses old attack strategies to build up a packet. It won't pass our verification and will be dropped immediately.

* The whole process is generalized and almost automatically, the only human assistance is when the user provides the target field and its static value.

## Building A Wrapper Struct And Wrapper Function

### Description

The main idea of this mutation is: we use a wrapper struct to contain the target struct we want to manipulate, and we use a wrapper function to call the target function we want to mutate. The wrapper struct/function is created by us, the target struct/function is original struct/function existed in the application. The target struct will be a field member of the wrapper struct. By doing this, we will do some operations in the wrapper struct/function without touching the existed struct/function, which can make the mutation clearer, more structured and easy to deploy to different application. And this mutation can actually cover our previous mutation, changing existed static field. Thus, it's not exactly a completely different new mutation strategy, it's a new scheme that we use to do different mutations.

For example, for our previous mutation, we can use a field member of the wrapper struct as *key value* without inserting an extra field into the target struct. We can also verify the value and take properly measures in the wrapper function so as to change the target function less. We can also dynamically change the *key value* in the wrapper function without adding a new function to do this.

This mutation can be done on IR level or source-code level. We prefer to IR level since we already did many things on IR level, and IR-level changes don't require the recompilation. We plan to use Python library, [LLVMlite](https://github.com/numba/llvmlite), as our tool to do this. We will inject the wrapper struct/function. The wrapper function will call the target function at the end of it, and all calls to the target function will be replaced to call the wrapper function. The wrapper struct will be injected and called inside the wrapper struct.