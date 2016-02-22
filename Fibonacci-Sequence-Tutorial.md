This week's blog entry will be a little different. You know all the wonderful tutorials you've been finding and using since you started The Iron Yard? Now it's time to give back with your own.

Write one tutorial-style post that explains one technical thing you've learned in the past two weeks.

---

_By considering the terms in the Fibonacci sequence whose values do not exceed 4 million, find the sum of the even-valued terms._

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

---
###Sources Cited###
1. https://en.wikipedia.org/wiki/Fibonacci_number