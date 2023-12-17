## When to simplify

When books ask us to "simplify" an expression, they usually mean to get it in as small a form as possible, one that requires little writing but still conveys the same value. For the most part this is correct. However, "simple" can be somewhat relative. Take for instance the following equivalent expressions. Which form is "simpler"? It will depend on the problem or purpose.


| $5 \dfrac{1}{3}$ | $= \dfrac{16}{3}$ |
|---|---|
| The mixed form $5 \frac13$ is familiar and has the advantage of easily communicating where this number is compared to other numbers on the number line, and contains all important information about the division that led to it. The problem is that in algebra, adjacency usually implies multiplication, which makes this form ambiguous. Do we mean $5+\frac13$ or $5 \cdot \frac13$?  |  What is often called "improper" form is actually "proper" in that it is preferred for algebra and all math classes afterwards. It avoids the confusion mentioned, and allows us to more easily do certain arithmetic / algebraic operations such as evaluating $\frac{16}{3} \cdot \frac{5}{8}$.   |

| $\sqrt{2}$ | $\approx 1.414$ |
|---|---|
| $\sqrt{2}$ saves a lot of writing and is a perfectly exact representation of "the number you square to get 2". The square root of 2 is irrational so it has a decimal expansion that neither terminates nor repeats. No human can write, and no calculator can store, enough decimal places to give us the true value of $\sqrt{2}$.   |  1.414 is an approximation that gives us an idea of where this number is compared to other numbers on the number line, and is needed for practical measurements. But it is deceiving; one might be tempted to continue it 1.4141414... but its true value is closer to 1.4142135. Also, its square is 1.999396, which is very close but not equal to 2. Every approximation introduces roundoff error. |

| $(x+1)^4$ | $= x^4 + 4x^3 + 6x^2 + 4x + 1$ |
|---|---|
|$(x+1)^4$ is simpler when considering solving $(x+1)^4=16$, or reducing $\dfrac{(x+3)(x+1)}{(x+1)^4}$. It is also the only acceptable answer if we are given $x^4+4x^3+6x^2+4x+1$ and we are explicitly asked to factor it. | $x^4+4x^3+6x^2+4x+1$ is simpler when investigating polynomial properties, such as end behavior. It is also the only acceptable answer if we are given $(x+1)^4$ and we are explicitly asked to expand it. 

_"So how far should I simplify on a test?"_

Here is what you should be able to do easily without a calculator. I take off point(s) if these are not done, or done incorrectly:

* Do all arithmetic. If your answer consists only of numbers, add/subtract/multiply/divide down to a single number. Evaluate all exponents; $(−4)^3$ should be written as -64.
* If there is uneven division, always convert fractions to improper form, never mixed form! See above.
* Decimal form is acceptable if the fraction results in terminating decimals. If the answer was 41/20, I would also accept 2.05. If the answer was 5/3 and you wanted to write it as a decimal, I would only accept $1.\overline{6}$ (with the repeating bar!) This is why 5/3 is preferred; it's short, exact, can be done without a calculator, and usually easier to work with on the way to the answer.
* Only round/approximate the FINAL answer, not any numbers in between. If you must approximate in the middle, use plenty of decimal accuracy (e.g. 6 decimal places) and only round to 2 decimal places in the final answer. If we round off in the middle of calculations, the error introduced is carried forward ("error propagation") and may affect the final answer drastically. For instance, with function $f(x)=x^{10}$, the difference between 1.41 and 1.414 is small, but the difference between the output values is nearly 1: $1.41^{10}=31.059261594$, while $1.414^{10}=31.951709176$
* I will not ask you to do anything by hand that requires a calculator. For instance, I may ask you to simplify $\sqrt{12}$ to get $2\sqrt{3}$, but you will never need to work out a decimal approximation of either one of these by hand. (There is an algorithm to do square roots by hand, but I don't know it by heart yet.) In the end, if you're not sure, first read the instructions. If still stuck, ask me. During a test I can answer questions about instructions or answer format.


## When to distribute

As soon as you learn the distributive property, there is the impulse to distribute everything! Sometimes this instinct is correct but not always. Knowing when to distribute can be the difference between 1 point and full points on a problem.

In the order of operations, **Powers (and roots)** come before **Multiplying (and dividing)** which come before **Adding (and subtracting)**. An operation in this chain distributes over the operation immediately after it, but no further.

|Examples|Rule|
|---|---|
|$(a+b)n = an+bn \hspace{1cm} (a-b)n = an-bn$ <br><br> $\dfrac{a+b}{n} = \dfrac{a}{n} + \dfrac{b}{n} \hspace{1cm} \dfrac{a-b}{n} = \dfrac{a}{n} - \dfrac{b}{n}$|Here is the original distributive property you learned: Multiplying distributes over addition. It's worth noting here that denominators don't "split" in this way, that is, $\dfrac{a}{b+c} \neq \dfrac{a}{b} + \dfrac{a}{c}$. To see why, remember that division is just a kind of multiplication. $\dfrac{a+b}{n}$ distributes because it is equal to $(a+b)\frac{1}{n}$, while $\dfrac{a}{b+c}$ becomes $a\dfrac{1}{b+c}$ and there is nothing to distribute.|
|$(a \cdot b)^n = a^n \cdot b^n \hspace{1cm} \sqrt[n]{a \cdot b} = \sqrt[n]{a} \cdot \sqrt[n]{b}$ <br><br> $(\dfrac{a}{b})^n = \dfrac{a^n}{b^n} \hspace{1cm} \sqrt[n]{\dfrac{a}{b}} = \dfrac{\sqrt[n]{a}}{\sqrt[n]{b}} $|Powers distribute over multiplication.|


$\textcolor{red}{hello}$



