**README FIRST: This is the page that shows our previous thoughts about how to locate parser functions. For now, we are using IR-level static analysis to do this job, but we leave this page here for recoding and potential inspirations for future.**

## Parser Identification Algorithms

This will contain all the details of our approaches for finding parser-related functionality

### Search-based Heuristic

Our initial approach for finding **parser-related code** is to start at a `read` call from a network socket. We start our forward slice there, with the message struct being the slicing criterion, and terminate when we get to a network socket `close` call.

An alternative to this is to start at the socket being `closed` and slicing backward to the main program loop. See table below.

The corresponding approach for finding **message construction-related code** is to start a backward slice from a `write` call to a network socket, again with the message struct being the criterion and the termination point set to the main program loop.*

**Long**: Can we terminate at the def site where the written data is initialized? Would this narrow the slice? 

\* Note: this approach is not fully tested yet and may be a bit too permissive for narrowing our focus.

| Entry | Criterion | Output | Recall |
| --- | --- | --- | --- |
| `packet__write` | {message struct, `__assert_fail`, `net__write`} | all message construction-related code | --- |
| `net__socket_close` (backward)  `net__socket_listen` (forward) | {message struct, `handle__packet`, `packet__read`} | all message parsing-related code | --- |
| `loop_handle_reads_writes` | `packet__read` | --- | --- |

## Mapping generation

### The Whole Process of Mapping Generation

The set mapping generation is a two-step process:

First, **program slicing**. The input of this step is the application we want to target, the outputs are two lists. One list is all the reading-related functions, and the other list is all the writing-related functions.

Second, **taint analysis/DFA**. The inputs are two lists and the application, the output is a function (set) mapping. We tag functions from the two lists and observe them during the process of packet construction and parsing to get two mappings containing links between packets (fields) and corresponding construction/parser functions (sets). Then we combine two mappings and get the final mapping between the sets with the shared packet field (function set mapping _via_ a shared field).

### Two plans of mapping generation

Plan A(**best**): We try to get a **field-level mapping**. It's a function-to-function mapping, each function (set) in the mapping corresponds to a field in the packet. In addition to getting the exact and detailed correspondences, the mapping also makes it easier to do the synchronous mutation in next paper. We can use polytracker-like way to get the parser-side mapping (a mapping contains links between parser functions and corresponding packet fields, byte-/bit-level). The harder part is getting the construction-side mapping (a mapping contains links between construction functions and corresponding packet fields, byte-/bit-level), since for the construction-side taint analysis, we don't have packet inputs.

Plan B(**backup**): We try to get a **message-/packet-level mapping**. It's a set-to-set mapping, each function set in the mapping corresponds to a type of message. This is easier than Plan A since we don't need to get links between construction functions and corresponding packet fields, we only need to get each set of construction functions used to generate each type of packet. This is a coarse-grained analysis. The flaw of this plan is it's harder than Plan A to achieve the synchronous mutation in next paper.

### Slicing-part Results Generation(First Step)

We use program slicing to get two lists, construction-functions list and parser-functions list. They can help us to minimize the set of functions we need to tag and observe in the taint analysis.

**Note:** All functions we observe or record in the parser-/construction-part mapping generation are functions we get from the program slicing.

### Parser-part Mapping Generation(Second Step)

Whether it's Plan A or Plan B, the parser-part mapping generation is the same. We use a ploytracker-like way to get parser-side mapping (a mapping contains links between parser functions and corresponding packet fields, byte-/bit-level). Based on this mapping, we can also get a message-/packet-level mapping.

### Construction-part Mapping Generation(Second Step)

**A thought for Plan A**: We restrict the application to build packets in a fixed memory. Each time, the fixed memory only contains one packet. When the application starts to construct a packet, we record each (function call + timestamp) and (change in the fixed memory + timestamp). Then we can get a field-level construction-side mapping. It will show us the links between construction functions and corresponding packet fields. After that, this packet will be an input of parser-side analysis and find corresponding parser-side field-level mapping. Finally, combine two mappings and get the final field-level mapping.

**A thought for Plan B**: When the application construct a type of packets, we record all function calls during the construction, so we can get a type of packets and corresponding construction function set. Then we use this type of packets as inputs of parser-side analysis and find corresponding parser-side packet-level mapping. Finally, combine two mappings and get the final packet-level mapping.