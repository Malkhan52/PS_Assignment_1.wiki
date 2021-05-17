## Blockchain Assignment


In this project you will create your own blockchain.  As explained in the file `hasher.ipynb`, a blockchain is basically a hash linked list plus proof of work.

In this directory you will see a directory called `sample_chains`.  These are examples of the kind of thing you have to produce. There are two sample chains at the moment:  a B chain and a C chain.  Let's look at the B chain.

```
::::::::::::::
B1.txt
::::::::::::::
Data: Hunter Johnson
Nonce: 1037038907056853952140298
PrevHash: 0
::::::::::::::
B2.txt
::::::::::::::
Data: Financial Weirdness
Nonce: 402974561925045447774073
PrevHash: 00000052fee7e563ba9dddbd55c86dce48006bb197a7b0cbbee13a63b08f4479
::::::::::::::
B3.txt
::::::::::::::
Data: I'm a nutjob
Nonce: 944546303283068318547226
PrevHash: 0000000161410b4e3e31de244403d7f621dbd3102caf3fbc9bdcdfdc64dbfd92
::::::::::::::
B4.txt
::::::::::::::
Data: Buy ravens now while you can!
Nonce: 1149926695026076568495441
PrevHash: 000000491154ad061751b3fca32f7a29911e83c975a97a9cacd17c5266188d8f
::::::::::::::
B5.txt
::::::::::::::
Data: Invest in used cars
Nonce: 244385077047559334863205
PrevHash: 000000379d40dbb745dc9022f8afb5a9523bb59d90307eb63111a8328580e38c
```

There are five blocks in the chain: B1.txt, B2.txt, B3.txt, B4.txt and B5.txt.

Each of these blocks is a file with three fields.

1. Data

1. Nonce

1. PrevHash

The Data field can contain any data in priciple. In bitcoin the data is data about financial transactions in a virtual currency.  In our example the data is just silly messages.  The second field is the Nonce field.  This contains a number.  The purpose of the nonce is to make the hash of the block low.  Exactly how low depends on the difficulty level of the chain.  In this example we require all blocks to have SHA256 hashes that begin with 24 zero bits (3 zero bytes).  As a consequence, to "mine" a block in this chain, about 16 million hashes must be performed.  A low hash is achieved by adjusting the nonce until the hash of the block meets the desired criteria.  This is like a lottery in many ways, if the proof of work is being done in a distributed fashion.  Observe that the hashes of all blocks satisfy the difficulty requirement:


```
00000052fee7e563ba9dddbd55c86dce48006bb197a7b0cbbee13a63b08f4479  B1.txt
0000000161410b4e3e31de244403d7f621dbd3102caf3fbc9bdcdfdc64dbfd92  B2.txt
000000491154ad061751b3fca32f7a29911e83c975a97a9cacd17c5266188d8f  B3.txt
000000379d40dbb745dc9022f8afb5a9523bb59d90307eb63111a8328580e38c  B4.txt
00000079469b12fead64cb49e61e1640cf74d899c55918b5ecae50bbf0a9b3e0  B5.txt
```

The final field is PrevHash which is what gives the chain its ordering.  Each subsequent block contains the hash of the previous block.  This gives the chain the property of a hash linked list.  If one block is changed, for example B1.txt, then to maintain the hash linked list property the proof of work must be redone for B2,B3,B4, and B5.  These two things give a blockchain its most essential feature:  deep blocks cannot be changed without performing a known amount of work. 

### Validating a chain

This directory comes with a python script called `verify` that validates a blockchain.  It makes sure that the chain is a hash linked list and that the hash of each block begins with at least 24 zero bits.  

You use the script like this:

```
$ ./verify sample_chains/B*
The chain ['sample_chains/B1.txt', 'sample_chains/B2.txt', 'sample_chains/B3.txt', 'sample_chains/B4.txt', 'sample_chains/B5.txt'] is valid at security level 232.
```

(This assumes that the chain is in the `sample_chains` directory.  Your chain will probably be in the same directory as `verify` in which case you do not need to type "`sample_chains/`". If your chain starts with a letter other than B in the file naming scheme then you need to adjust that as well.)

For the work you have to do it may be helpful to read and understand the code in `verify`, because some of it can be adopted to your purpose.

### Your job

Your job is simply to produce a new blockchain of length five.  The blockchain needs to be at the same security level as the sample chains, namely the SHA256 hash of each block needs to begin with 24 zero bits (3 zero bytes, or 6 zeros in hex representation).

You are provided with starter code that shows how to do some of the essential things like hashing, etc.  There is starter code both in python (`hasher.ipynb`) and C++ (`hasher.cpp`).  You are welcome to pursue either solution.

Be sure that your chain validates according to `verify` because that is how I will grade the assignment.

### Tips

I recommend that you pursue the python solution even if you don't already know python because

1. You really should learn python.
2. The python code runs about 6 times faster because it uses a highly optimized implementation of SHA256.
3. Python has built in support for 256 bit numbers, whereas in C++ this adds an extra level of complexity.
4. The python $\log_2$ function works seamlessly with 256 bit numbers, whereas I wrote my own klooge in the C++ solution.  (If you want to check difficulty by looking at the hex string that is fine too.)

You will notice that `hasher.cpp` uses the Boost library to get a 256 bit integer datatype.  This will run on Cocalc but you may need to install the library to work on another system (which may not be easy).  The C++ sha256 function was written by an individual (see the license in the files) and that is why it is not as fast as the python hashlib library.

The difficulty level in the assignment (24 leading zeros) is quite tough, requiring 16 million hashes on average to mine a block.  You might want to test your code on a much easier setting, for example only 16 leading zeros. Once you know the code works, up the difficulty and let the machine chug.

On my core i7 laptop the python solution takes about 5.5 minutes and the C++ solution takes about 30 minutes **when you compile with optimization level 3** (see the instructions in `hasher.cpp`).  If you do not set the optimization flag, the C++ solution can take 2 hours or more, even on a fast machine. (Again this is because hashlib is a highly optimized library and the C++ implementation of sha256 is forthright and for educational purposes.)

On Cocalc it is possible that this will take much longer.  But for me the python code runs about as fast on Cocalc as my local machine.










 
