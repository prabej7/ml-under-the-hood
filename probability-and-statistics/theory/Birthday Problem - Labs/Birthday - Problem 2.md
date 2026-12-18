The difference here is we do not define a previously predefined birthday date but from the $n$ number of student, we pick a student at random and check what is the value of `n` such that the probability of having a match with another student is greater than or equal to 0.5?

$$
\begin{aligned}
f(n) = 1 - \left(1 - \frac{1}{365}\right)^{n-1}
\end{aligned}
$$
$n-1$ because we remove the selected student.

With some calculations you get that 𝑓(𝑛)≥12 if and only if 𝑛≥log2log364365+1≈254.

[[Birthday - Problem 3]]