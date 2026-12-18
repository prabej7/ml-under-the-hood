Given two classrooms with `n` students, what is the value of `n` such that the probability of having a match is greater than or equal to 0.5 for any two students in each classroom?

$$Q = Q_1 \cdot Q_2 \cdot \ldots \cdot Q_{n-1} \cdot Q_n = \left(\left(1 - \frac{1}{365}\right)^{n}\right)^{n} = \left(1 - \frac{1}{365}\right)^{n^2}$$

Using the approximation $1 - x \approx e^{-x}$ for $x$ small,

$$Q \approx e^{-\frac{n^2}{365}}$$

Therefore, $$f(n) \approx 1 - e^{-\frac{n^2}{365}}.$$ 

Thus, $f(n) \geq \frac{1}{2}$ if $n \geq \sqrt{\log(2) \cdot 365} \approx 15.9 \geq 15$
