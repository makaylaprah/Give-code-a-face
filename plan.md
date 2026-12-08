START

SET the fare rules:
    short limit to 5 km, medium limit to 15 km, maximum distance to 100 km
    base fare to GHS 3.00
    medium rate to GHS 0.50 per km, long rate to GHS 0.40 per km
    peak surcharge to 20 percent, student discount to 25 percent

DISPLAY the title "Trotro Fare Estimator"

INPUT distance in km (as text)
INPUT peak answer (yes or no), remove spaces and make lowercase
INPUT student answer (yes or no), remove spaces and make lowercase

Input checking
IF the distance is not a valid number THEN
    DISPLAY "please enter the distance as a number"
ELSE IF the distance is 0 or less OR more than 100 km THEN
    DISPLAY "distance must be more than 0 km and at most 100 km"
ELSE IF the peak answer or the student answer is not yes or no THEN
    DISPLAY "please answer yes or no for peak time and student"
ELSE
    Convert the distance to a decimal number

    Decision 1: distance band
    IF the distance is at most 5 km THEN
        fare is the base fare
    ELSE IF the distance is at most 15 km THEN
        fare is the base fare plus (distance minus 5) times the medium rate
    ELSE
        fare is the base fare plus 10 times the medium rate
        plus (distance minus 15) times the long rate
    END IF

    Decision 2: peak time
    IF the peak answer is yes THEN
        fare is the fare increased by 20 percent
    END IF

    Decision 3: student discount (applied after peak time)
    IF the student answer is yes THEN
        fare is the fare reduced by 25 percent
    END IF

    DISPLAY "Estimated fare: GHS" and the fare with 2 decimal places
END IF

END