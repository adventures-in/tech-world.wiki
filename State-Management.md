# Initial Decisions 

Let's start with something similar to the Chat App, which I will call: 

`Provider + BLoC-like Services` 

If this setup becomes unwieldy, let's consider something more structured, like Redux.

The only specification I know of for BLoC is the talk where the pattern was introduced by one of the authors. 
23 mins in: https://youtu.be/PLHln7wHgPE?t=1379 

1. Inputs and outputs are simple Streams/Sinks only 
2. Dependencies must be injectable and platform agnostic 
3. No platform branching allowed 
4. Implementation can be whatever you want if you follow the previous rules 
   a. But may I suggest reactive programming? 