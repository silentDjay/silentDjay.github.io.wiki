This week's blog entry will be a little different. You know all the wonderful tutorials you've been finding and using since you started The Iron Yard? Now it's time to give back with your own.

Write one tutorial-style post that explains one technical thing you've learned in the past two weeks.

_By considering the terms in the Fibonacci sequence whose values do not exceed 4 million, find the sum of the even-valued terms._

    var fibNacho = 1;
    var prevNacho = 0;
    var sumEvenNacho = 0;
    var fibNachoKeep;
    while (fibNacho <= 4000000) {
    if (fibNacho % 2 === 0){
        sumEvenNacho = sumEvenNacho + fibNacho;
    }
    fibNachoKeep = fibNacho;
    fibNacho = fibNacho + prevNacho;
    prevNacho = fibNachoKeep;
    }
    console.log(sumEvenNacho);
