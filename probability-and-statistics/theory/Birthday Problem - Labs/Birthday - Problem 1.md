The first problem tries to answer the question: given a pre-defined date, what is the value of `n` such that the probability of having a match is greater than or equal to 0.5?

### **Analytical Solution**:

Definition:
- Predefined birthdate = $D$
- Probability = $P$, $P = f(n)$ where $n$ is the number of students
- Events:
	- $S_i$ as the $i-th$ student has birthday in the day $D$.
	- $S_i^c$ as the complement of the $S_i$ 

To find the minimum $n$ such that $f(n) >= 5$

$$
\begin{aligned}
f(S_i) &= \frac{1}{365} \\
f(S^c) &= 1 - f(S_i) = 1 - \frac{1}{365} \\
f(S)   &= 1 - f(S^c) \\
f(S) &= 1 - \left(1 - \frac{1}{365}\right)^n
\end{aligned}
$$


for which value of 𝑛, 𝑓(𝑛)≥12?

$$
\begin{align}
 1 - \left(1 - \frac{1}{365}\right)^n &\geq \frac{1}{2} \textit{, passing 1 to the other side and multiplying by -1}\\
\left(1 - \frac{1}{365}\right)^n &\leq \frac{1}{2}\\
\left(\frac{364}{365}\right)^n &\leq 2^{-1} \\
\log{\left(\frac{364}{365}\right)}^n &\leq \log{2^{-1}} \\
n \log{\left(\frac{364}{365}\right)} &\leq -\log{2}\\
\end{align}

$$

Now, using a calculator you can easily find that log2≈0.693 and log364365≈−0.003, the last inequality becomes

𝑛⋅(−0.003)≤−0.693,

which is equivalent to 𝑛≥0.6930.003=253.

Next: [[Birthday - Problem 2]]





