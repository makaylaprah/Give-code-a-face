Give Code a Face: Trotro Fare Estimator
Name: MAKAYLA PRAH
Cohort A
Brief chosen: Trotro fare estimator
Live app: https://farewise-peak-student.lovable.app

How to run main.py
1. Go to colab.research.google.com and click New notebook.
2. Copy the code from main.py and paste it into a code cell.
3. Click the Run button the play icon.
4. Type the distance in km and press Enter.
5. Type yes or no for peak time and press Enter.
6. Type yes or no for student and press Enter.
7. The estimated fare or an error message is printed below.

5 tests: distance in km, peak time (yes/no), student (yes/no).
lovable
distance in km: 3, peak time: (no), student: (no) = GHS 3.00
distance in km: 3, peak time: (yes), student: (no) = GHS 3.60
distance in km: -3, peak time: (no), student: (no) = error
distance in km: 5, peak time: (no), student: (no) = GHS 3.00
distance in km: 40, peak time: (yes), student: (yes) = GHS 16.20
python
distance in km: 3, peak time: (no), student: (no) = GHS 3.00
distance in km: 3, peak time: (yes), student: (no) = GHS 3.60
distance in km: -3, peak time: (no), student: (no) = error
distance in km: 5, peak time: (no), student: (no) = GHS 3.00
distance in km: 40, peak time: (yes), student: (yes) = GHS 16.20


Differences found and how I fixed or explained them: none.

Reflection
I can still recognise the fare bands, the peak vharge, the student discount and the 100 km limit in the app. The yes or no input check disappeared, because swiping buttons replaced typed answers. The app never gave a different answer from my Python. I confirmed this by running the same five tests in google Colab and in the app. Lovable added a tagline and an "Up to 100 km" that I didn't ask for, which was unnecessary but didn't change anything. Commuters and students could use it, but I would first check the fares against real trotro prices.