Probability of any event given that other event has already been occurred.

**Example:**
What is the probability of landing on head twice? (i.e. $P(HH | \text{ 1st is H})$)
$$
H = HH, HT  \newline
T = TH, TT
$$
Since the first event is fixed to be $H$, the sample space is reduced to 2 ($HH, HT$):
so $$P(HH | \text{ 1st is H}) = \frac{1}{2} = 0.5$$
### **Connecting Product Rule**
1. **For independent events**
$$
P(A \cap B) = P(A) \times P(B) 
$$

Since the event $A$ doesn't affect the probability of occurring event $B$, we don't have $P(B | A)$, i.e. the probability of event $B$ given that event $A$ has occurred.

2. For dependent events:
$$
P(A \cap B) = P(A) \times P(B|A)
$$
Here, since the event $B$ dependent the event $A$, we including the probability of $B$ given that $A$ has already occurred i.e. $P(B |A)$

Next: [[Birthday - Problem 1]]




