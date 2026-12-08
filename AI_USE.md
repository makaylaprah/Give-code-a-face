Platform: Lovable
prompt 1 (first version): 
# Input
# strip() removes extra spaces and lower() makes the answer lowercase, so "Yes" and " YES " both work
distance_text = input("Distance in km: ")
peak_answer = input("Is it peak time? (yes/no): ").strip().lower()
student_answer = input("Are you a student? (yes/no): ").strip().lower()

# Input checking
# remove one "-" and one "." so that "-5" and "4.5" can be tested
# Anything left that is not a digit (like "abc") is rejected.
is_number = distance_text.lstrip("-").replace(".", "", 1).isdigit()

if not is_number:
    print("Error: please enter the distance as a number, e.g. 7.5")
elif float(distance_text) <= 0 or float(distance_text) > MAX_DISTANCE:
    #  reject zero, negative AND too long trips
    print("Error: distance must be more than 0 km and at most", MAX_DISTANCE, "km.")
elif peak_answer not in ("yes", "no") or student_answer not in ("yes", "no"):
    # the peak and student answers must be exactly yes or no
    print("Error: please answer yes or no for peak time and student.")
else:
    distance = float(distance_text)

    # Decision 1: distance band (chained if / elif / else) ----------
    if distance <= SHORT_LIMIT:
        # Short trip: flat base fare
        fare = BASE_FARE
    elif distance <= MEDIUM_LIMIT:
        # Medium trip: base fare plus a rate for every km beyond 5
        fare = BASE_FARE + (distance - SHORT_LIMIT) * MEDIUM_RATE
    else:
        # Long trip: fare at 15 km plus a lower rate for every km beyond 15
        fare = BASE_FARE + (MEDIUM_LIMIT - SHORT_LIMIT) * MEDIUM_RATE \
               + (distance - MEDIUM_LIMIT) * LONG_RATE

    # Decision 2: peak-time surcharge
    if peak_answer == "yes":
        fare = fare * (1 + PEAK_SURCHARGE)

    # Decision 3: student discount (applied after the surcharge) 
    if student_answer == "yes":
        fare = fare * (1 - STUDENT_DISCOUNT)

    # Output
    # format(".2f") shows the fare with 2 decimal places, like money
    print("Estimated fare: GHS", format(fare, ".2f"))


prompt 2: 
specifying fare charge
Fare is GHS 3.00 up to 5 km, then 0.50 per km up to 15 km, then 0.40 per km beyond 15 km. Peak adds 20%, then students get 25% off. Use the exact same rules as my Python code.

prompt 3: 
changing wording
change Tell us about your trip and see what it should cost before you board. to Tell us about your trip to see estimated fare