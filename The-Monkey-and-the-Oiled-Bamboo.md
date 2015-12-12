The problem gives an increasing array of numbers, which is the corresponding height of a rung in the given ladder. Your goal is to reach the last rung of the ladder. You cannot skip any rung on your way upwards.

You have current strength of 'k'. The importance of your strength is that it allows you to climb a height of at most 'k' units. If you climb exactly 'k' units , then your strength decreases by 1 unit.

This problem can be solved with the binary search approach. Suppose if you can climb with current strength , k', then you can climb with all strength k'' such that, k''>k'.

So, for solving the problem, we define the smallest k, let's assume it to be 0, and the maximum k is , 10^7, because maximum possible height of a rung is 10^7.

Now, we choose the middle value among this range - [0,10^7] 
and check if it possible to reach the topmost rung with this value.(It is calculated separately in a function)
If we can then we update our answer, to be equal to this value. Now, since it is possible to reach the topmost rung for all values greater than or equal to our currently found answer.

We redefine our range as   - [low,currentlyValue-1]
and we iterate.

if it is not possible to reach the top with the current value, then we cannot for any of the lower value. So, we  update our range as - [currentValue+1, high].
and we iterate.

We keep on doing until low<=high. 