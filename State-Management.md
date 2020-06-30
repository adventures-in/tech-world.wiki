# On Second Thought (initial thoughts below) 

Let's just use Redux, the structure and the level of transparency you get into how state changes as the app runs makes messing about with other approaches not worth the bother, imo. 

# Initial Decisions 

Let's start with something similar to the Chat App, which I will call: 

`Provider + BLoC-like Services` 

If this setup becomes unwieldy, let's consider something more structured, like Redux.

The only specification I know of for BLoC is the talk where the pattern was introduced by one of the authors. 
23 mins in: https://youtu.be/PLHln7wHgPE?t=1379 

### BLoC Design Guidelines 
1. Inputs and outputs are simple Streams/Sinks only 
2. Dependencies must be injectable and platform agnostic 
3. No platform branching allowed 
4. Implementation can be whatever you want if you follow the previous rules 
   a. But may I suggest reactive programming? 

### UI Design Guidelines 
1. Each "complex enough" component has a corresponding BLoC 
2. Components should send inputs "as is"
3. Components should show outputs as close as possible to "as is" 
4. All branching should based on simple BLoC boolean outputs 
