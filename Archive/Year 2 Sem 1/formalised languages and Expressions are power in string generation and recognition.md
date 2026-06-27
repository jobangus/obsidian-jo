#cs/language/regex #cs/computation

What is the concept that we are talking about? It is about a set of strings that are accepted.

Induction definitions:
1.  a word is a string that has 'a', 'b' , or the empty string epsilon
2.  a language is the set of words that are in that language

We can have a language that contains any amount of 'a' or 'b' in any arrangement. This is the universal language. We can have a language that has an even amount of letters. This language can be expressed in what's called a regular expression. We use boolean operators and the kleene star as our operators. the universal language is (a U b)\*, which is aptly read as A or B as little as zero and up. In contrast, the even language would be ((a U b)(a U b))\*.

So we can try and find regex that relates to a statement. 

We also have Finite automatas which describe a system that has states it could be in and transitions to reach different states. It has a start state and an End state. Deterministic FAs must have states with all letters as transitions, typical 'a' and 'b'. If our set of transitions do not end at an end state, it is not accepted. So it is another way to represent a regex.

It turns out that Kleene's theorem allows us to convert regex to an DFA, FA, GNFA and back to regex. I am not entirely sure why is this useful.

### Converting from regex to DFA.
1.  state with a start state and end state with the transition being the entire regex.
2. The ways to intepret the expression as transitions are as follows:
  a OR b - start state has two transitions each going to different states with a and b transitions respectively. 
  a AND b - start state goes to a new state with a, and that new state must go to another state with b. 
  a* - we must add a state in the middle, and the transition in and out of the state are epsilon. Then the newly created state is transitioning to itself with a.

And that is basically it. 

### Converting DFA to FA
