This problem focuses on finding match between two students. 

Given a classroom with students, what is the value of `n` such that the probability of having a match is greater than or equal to 0.5 for any two students?

 let's define $𝑄𝑖$ as the probability that the $𝑖-th$ student has birthday different from the previous students $1,…,𝑖−1$. Note that $𝑄1=1$, because there is no previous student. Note also that,

$$
\text{Given that first student is selected:} \\ \\
Q_2 = \frac{364}{365} \\ \\
\text{Given that second student is selected:} \\ \\
Q_2 = \frac{363}{365} \\ \\
$$
Generalization:
$$
Q_n = \frac{365 - (n-1)}{365}
$$

Since you assume that you are choosing students independently from each other, then the probability of picking $𝑛$ students that **don't have their birthday in common** is just the product of all $𝑄_n$. Let's call it $𝑄$, so:

$$
\begin{aligned}
Q &= Q_1 \times Q_2 \times Q_3 \times ..... \times Q_{n-1} \times Q_n \\ \\
Q &= 1 \cdot \frac{364}{365} \cdot \frac{363}{364} \cdot ... \frac{365 - (n - 2)}{365} \cdot \frac{365 - (n - 1)}{365}
\end{aligned}
$$
Therefore, if $n\geq23$ then $P \geq \frac{1}{2}$.

Next: [[Birthday - Problem 4]]