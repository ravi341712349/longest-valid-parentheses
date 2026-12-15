Given a string of '(' and ')', this finds the length of the longest valid parentheses substring.

I use a stack of indices that starts with -1. A '(' pushes its index. A ')' pops, and if the stack becomes empty, that index becomes the new base. Otherwise the valid length is the current index minus the top of the stack.

Time: O(n), Space: O(n)