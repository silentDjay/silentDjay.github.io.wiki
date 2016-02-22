This tutorial will cover one of week 2's homework assignments:

_By considering the terms in the Fibonacci sequence whose values do not exceed 4 million, find the sum of the even-valued terms._

Here is a solution to this problem, written in JavaScript:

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

Here, we are declaring, or creating, a new variable (with the _var_ JavaScript keyword) called _fibNacho_, and we are assigning to it an initial value of 1, a number. As you'll see later in the tutorial, you'll see that fibNacho is intended to store the 'current' Fibonacci number in the sequence.

    2     var prevNacho = 0;

We also declare a variable called _prevNacho_ and assign it the value of 0. Given this variable's and fibNacho's initial values, we can see that this particular solution starts the Fibonacci sequence with 0 and 1.

    3     var sumEvenNacho = 0;

Yet another new variable, called _sumEvenNacho_, is given the value of 0. This variable will keep track of the sum of the even Fibonacci numbers (and will eventually have the value of the answer to the problem itself).

    4     var fibNachoKeep;

And our final variable, _fibNachoKeep_, is declared but not given any initial value; variables needn't be given initial values when they are created. As is suggested by its name, this variable will store the value of one of the Fibonacci numbers so that we can modify our other variables and continue iterating our sequence without losing important data before we do with it what we want.

    5     while (fibNacho <= 4000000) {

Here's where the fun starts. A _while_ loop is a control flow statement, available in many programming languages in addition to JavaScript, which allows code to be executed repeatedly based on a boolean parameter, in this example, _fibNacho <= 4000000_. A _boolean_ is a statement that returns two and only two possible values: **true** or **false**. We can interpret this in plain english as 'while the variable fibNacho's value is less than or equal to (<=) four million (4000000), execute the code between the next opening curly brace ({) and the ending curly brace (}, on line 12).' The code inside the while loop will be run as many times as it takes until the value of fibNacho is greater than 4 million.

    6       if (fibNacho % 2 === 0){

This is the first line of code inside our while loop. An _if statement_ ensures certain criteria before executing the code within its own set of curly braces, opening at the end of this line and ending in this example on line 8. The if statement  qualifying criteria is determined within the parentheses following our 'if'. What is typically referred to as the percent sign (%) is the 'remainder' symbol in JavaScript. Its function is to return the remainder of the division of two numbers. In this example, fibNacho % 2 returns the remainder of the value of fibNacho divided by 2. The triple equal sign (===) is what is called a 'strict equality', and it differs from the assignment statement you saw, a single equal sign (=), with the variables we declared on lines 1, 2, and 3. To summarize, this if statement is checking to see whether the current value of fibNacho (remember, our 'current' Fibonacci number) is evenly divisible by 2, i.e. has a remainder of 0. If the remainder IS 0, then the code within the curly braces will be executed, starting with line 7, moving on to the code after the if statement when it is done. If the remainder is ANYTHING other than 0, the program will skip the code inside the if statement and move on to the next line after the closing curly brace, in this example, line 9. 

    7           sumEvenNacho = sumEvenNacho + fibNacho;

This is the code that will execute if the if statement criteria are met. On this line, we are assigning a new value (with '=') to the variable sumEvenNacho (already declared with a value of 0 on line 3). To get the new value we are adding (with '+') the current value of sumEvenNacho to the current value of fibNacho. It is important to remember that variables can be updated any number of times before a program is complete. Often, as is the case here, we update variables multiple times via iterative processes like while loops. 

    8       } 

This line ends the code within the if statement we started on line 6. 

    9       fibNachoKeep = fibNacho;

On this line, we are assigning an initial (and new, as the while loop iterates) value to the variable fibNachoKeep (remember, we didn't assign a value for this variable when we created it on line 4). We are giving fibNachoKeep the value of the current value of fibNacho, our 'current' Fibonacci number.

    10      fibNacho = fibNacho + prevNacho;

This is the line that creates our Fibonacci sequence. Remember, each subsequent number in the Fibonacci sequence is the sum of the previous two. Here we are assigning fibNacho the value of the current value of fibNacho (our 'current' Fibonacci number) plus the current value of prevNacho (our 'previous' Fibonacci number). Now we have a new 'current' Fibonacci number. 

    11      prevNacho = fibNachoKeep;

And here we get our new 'previous' Fibonacci number. We assigned fibNachoKeep the value of our 'current' number on line 9 (before we updated fibNacho's value on line 10), and now we are giving our 'previous' Fibonacci number that value. We've now remembered all values in our sequence that we'll need to create our next number after we've done with the current one what we want. 

    12    }

On this line, we close our the while loop we started on line 5. The while loop knows what it has to do at this point - it goes back to the boolean statement we gave to it when we initialized it on line 5. So we'll again check whether the current value of fibNacho is less than or equal to 4 million. If it still meets that requirement, the program will execute the code within the while loop again. And again. And again. Until...

    13    console.log(sumEvenNacho);

fibNacho is greater than 4 million, when we will "print" (via console.log()) the current value of sumEvenNacho, which if calculated via this (and any other correct solution), is 4,613,732.

---

###Sources Cited###
1. https://en.wikipedia.org/wiki/Fibonacci_number
2. https://en.wikipedia.org/wiki/While_loop
3. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Arithmetic_Operators