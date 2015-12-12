This problem is essentially similar to - The Monkey and the oiled bamboo.

An array of containers is given where each container has milk filled completely into it. The capacity of each container is given in an array. 

The milk is to be transferred from these containers to **other containers of equal size**. But we only know that how many containers (of equal size) can be used. Given this info and other constraints, we have to find the minimal uniform size of such containers.

We use binary search for this problem because, if container size,C, can be used for the task then, all the size > C are also valid. Now, we need to look for sizes < C. 

Similarly, if we current container size, C, cannot be used to contain all the milk according to the condition in the question, then we cannot for all sizes < C. So, we need to look for sizes > C.