This week's blog entry will be a little different. You know all the wonderful tutorials you've been finding and using since you started The Iron Yard? Now it's time to give back with your own.

Write one tutorial-style post that explains one technical thing you've learned in the past two weeks.

---

_By considering the terms in the Fibonacci sequence whose values do not exceed 4 million, find the sum of the even-valued terms._

Below is a solution to this problem, written in JavaScript:

    1     var fibNacho = 1;
    2     var prevNacho = 0;
    3     var sumEvenNacho = 0;
    4     var fibNachoKeep;
    5     while (fibNacho <= 4000000) {
    6       if (fibNacho % 2 === 0){
    7           sumEvenNacho = sumEvenNacho + fibNacho;
    8       } 
    9       fibNachoKeep = fibNacho;
    10      fibNacho = fibNacho + prevNacho;
    11      prevNacho = fibNachoKeep;
    12    }
    13    console.log(sumEvenNacho);


First, let's make sure we know what the Fibonacci Sequence actually is! From Wikipedia: "By definition, the first two numbers in the Fibonacci sequence are either 1 and 1, or 0 and 1 ... and each subsequent number is the sum of the previous two."

Let's look at this particular solution to the problem line-by-line

    1     var fibNacho = 1;

Here, we are declaring, or creating, a new variable (with the _var_ JavaScript keyword) called _fibNacho_, and we are assigning to it an initial value of 1, a number.

    2     var prevNacho = 0;

We also declare a variable called _prevNacho_ and assign it the value of 0.

    3     var sumEvenNacho = 0;

Yet another new variable, called _sumEvenNacho_, is given the value of 0.

    4     var fibNachoKeep;

And our final variable, _fibNachoKeep_, is declared but not given any initial value; variables needn't be given initial values when they are created.

    5     while (fibNacho <= 4000000) {

Here's where the fun starts. A _while_ loop is a control flow statement, available in many programming languages other than JavaScript, which allows code to be executed repeatedly based on a boolean parameter, in this example _fibNacho <= 4000000_. A _boolean_ is a statement that returns two and only two possible values: ####true#### or ####false####.

---

###Sources Cited###
1. https://en.wikipedia.org/wiki/Fibonacci_number
2. https://en.wikipedia.org/wiki/While_loop