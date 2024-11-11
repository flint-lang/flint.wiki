# Table of Contents

- [ARC: Automatic Reference Counter](#arc-automatic-reference-counter)
- [DIMA: Dynamic Incremental Memory Allocation](#dima-dynamic-incremental-memory-allocation)
    - [Data](#data)
        - [Data Slot](#data-slot)
            - [Empty Flag](#empty-flag)
            - [Array Flag](#array-flag)
            - [Shared Flag](#shared-flag)
            - [Immutable Flag](#immutable-flag)
        - [Data Block](#data-block)
        - [Data Head](#data-head)
    - [DIMA Explained](#dima-explained)
        - [Defragmentation](#defragmentation)
    - [Entities](#entities)
- [Weak References](#weak-references)


# ARC: Automatic Reference Counter

ARC describes a way of handling pointer references. Whenever a construct is initialized and referenced, this counter increments by one. If the "object" is dereferenced, the counter decreases by one. If the counter reaches zero, the memory allocated by that object then can savely be freed, because it can be assured, that nothing references this memory any more (otherwise, the counter would not have reached zero).

Flint only uses 64 Bit pointers, the size of the ARC can vary for each data structure. For `data`, there is a 24 Bit ARC available, while for `entities`, a 32 Bit ARC exists

# DIMA: Dynamic Incremental Memory Allocation

Flint does *not* use a garbage collector. Instead, it heavily relies on a custom memory allocation method called DIMA, which enables highly efficient memory allocation, deallocation, defragmentation and compacting. How and why DIMA works will be described in this chapter.

For one single type of data, DIMA consists of one `head` and multiple `blocks` which in of their own consit of many `slots`. Flint differentiates between `data` and entities, but they work very similar internally. Lets first focus on everything about `data` and then discuss the memory management utilities for `entities`.

## Data

### Data Slot

A data slot is a data structure which holds several informations, from left to right:

| Data Flags (8 Bit)    | ARC (24 Bits)    | The Data itself    |
|-----------------------|------------------|--------------------|
| 1 Bit: Empty Flag     |                  |                    |
| 1 Bit: Array Flag     |                  |                    |
| 1 Bit: Shared Flag    |                  |                    |
| 1 Bit: Immutable Flag |                  |                    |
| 1 Bit: Unused         |                  |                    |
| 1 Bit: Unused         |                  |                    |
| 1 Bit: Unused         |                  |                    |
| 1 Bit: Unused         |                  |                    |

By knowing the size of a data construct, the size of each slot now is fixed. 

The ARC for data slots is smaller (24 Bit) compared to the one used in entities (32 Bit), because it can very easily be assumed, that the same data is referenced by many different pointers not that often. In fact, through the decoupling of data, func and entities, the ARC counter of data will probably never exceed 10 for most use cases. 16 Bit also should be plenty for both data and entities, but it was decided that this separation of ARC sizes will be more future-proof for more applications.

The data itself is stored after the Flags and ARC. This means each data slot has the size of 4 Bytes + the data's normal size. For example, the following data construct

```rs
data Vector3i:
    int x = 0;
    int y = 0;
    int z = 0;
    Vector3i(x, y, z);
```

will take up 4 Bytes + 3 × 4 Bytes = 16 Bytes of memory per slot. 

#### Empty Flag

The empty flag determines whether the `slot` is empty. This Bit Flag also can be used for `Opt` types, where the object within that type may be zero. This empty flag will also be used by the `block` and `head` to initialize new data, find empty spots for arrays and much more. The Empty Bit is very important for the DIMA paradigm.
By making the first bit of the slot the empty flag, performance is improved and latency reduced.

#### Array Flag

This flag determines whether the slot is part of an array or not. This is mostly important for `defragmentation` and `array resizing`.

#### Shared Flag

This flag determines whether the data inside the slot is shared amongst multiple execution threads. If this bit is set, memory accesses to the data inside this slot are only possible with the use of mutex systems, which guarantee save memory access and deny race conditions.

#### Immutable Flag

This flag determines whether the data inside the slot is immutable, e.g. only readable but not writable. 


### Data Block

A `block` holds all the data slots and, just like the slot itself, holds some metadata.

| "ARC" (32 Bit) | Block Capacity (32 Bit) | The Slots |
|----------------|-------------------------|-----------|

The "ARC" (32 Bit) at the beginning of a block is similar to the ARC in a slot, but it is no actual ARC. It instead, holds the data of how many slots inside the block are occupied. This counter increases with each data allocation inside the block and decreases with every deallocation of slots. If this counter reaches zero, the whole block will be deallocated, similar to the ARC in slots, hence the name.

The Block Capacity (32 Bit) stores the maximum capacity of the block. This will become important later on, when we discuss the structure of `heads`.


### Data Head

A data head is like a "allocation manager" and it is crucial to how DIMA works. First, lets discuss the structure of a data head.

| Data Size (32 Bit) | Block Count (32 Bit) | "ARC" (32 Bit) | Default Data (variable) | Block Slots (variable) |
|--------------------|----------------------|----------------|-------------------------|------------------------|

The first number (Data Size) holds the size of the to-be-saved data in Bytes. This size determines the size of all later allocated data slots and makes the creation of new blocks much simpler. 

Then, the total number of active blocks (32 Bit) is saved. This value is important for resizing the data head when new blocks get created. 

After That, the "ARC" (32 Bit) is saved. It contains the total amount of saved data slots distributed to all data blocks. This value is important for `automatic defragmentation` of data.

Then, the default values for newly created slots are saved here. The default values are only stored once in memory, right here, this makes them fast and accessible when allocating new memory of that data type.

Finally, all the block slots are defined. A block slot contains of a single empty bit, signifying the absence of a block, and a pointer to the block.


## DIMA explained

Now, that the data structures are all clear, lets explain how DIMA actually works and how it is both simple and efficient. In the beginning, the data head will be created. It does not have any references to blocks for now, because blocks do not exist yet. When a new memory allocation is queued, the data head goes through all its blocks from left to right.

Initially, the block count is 0. This means, there are no blocks and no data can be allocated. Thus the block head creates a new block and references it at slot 0 of its block slots. The capacity of a block is dependent on its index inside the block slots. For the first slot, a block of capacity `16` will be created. The formula to calculate the block capacity is as follows: 

$$\text{block\\_capacity} = 2^{4 + \text{slot\\_id}}$$

Now, inside the newly created block, it is iterated from left to right for all data slots and the `empty bit` is checked. If the empty bit is set, this means that this slot is "free". The data which has to be initialized will then be saved into this slot, the `empty bit` is then unchecked.

This behavior continues until the block becomes full (in this case, when `16` elements are stored). When the block is full, a new block gets created at the slot index `1`, it will be able to hold `32` elements of the data. 

This is where the `Incremental` comes from in DIMA. Now lets look at the case where all elements from a block become empty and the block will be deallocated. First, the empty bit in the block slot will be set, and then the storage the block occupied in memory will be completely freed. Now, when the next block creation is queued, "old" blocks get re-created first, the empty bit will be flipped back off and so on. Through this incremental approach, Flint enables very fast and cache-efficient accesses for higher amounts of data. When only 10 data objects are accessed, it does not really matter much if they are continuously or not. When 1.000 data objects are accessed, it does matter indeed.

### Defragmentation

As time goes on, the data becomes more and more fragmented through many data blocks. To counter this, defragmentation is used. This is why the "ARC" counter in the data head is needed. A simple rule is applied: When there are less total allocated data objects than space in the biggest data block, an defragmentation is initialized. The defragmentation packs the data slots more densly together and removes empty spaces and then deletes the biggest block. The defragmentation will be done automatically, so developers do not need to worry about it. 

## Entities


# Weak References