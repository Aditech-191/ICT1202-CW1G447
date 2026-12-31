# Problem Analysis - Tea Leaf Buying Program
Case 30 Version F, Group 35
Analysed and tested by: Ddumba Norbert, VU-BCD-2607-2150-DAY

## Problem Statement
A tea buying centre needs a program to calculate how much to pay
a farmer for delivered tea leaves. Payment depends on leaf quality
grade and total weight. Wet leaves above an allowed limit attract
a deduction, so manual calculation can easily cause errors and
disputes between the farmer and the buyer.

## Inputs
- Leaf quality grade: 1, 2 or 3
- Total weight of tea leaves in kg: 1 to 5000
- Wet-leaf weight in kg: must not exceed total weight

## Processing
1. Validate grade is 1, 2 or 3
2. Validate total weight is between 1kg and 5000kg
3. Select price per kg: Grade 1 = UGX 600, Grade 2 = UGX 450,
   Grade 3 = UGX 300
4. Gross value = Total weight x Price per kg
5. If wet weight is above 10kg, excess = Wet weight - 10
6. Deduction = Excess x UGX 200
7. Amount paid = Gross value - Deduction

## Outputs
- Price per kg applied
- Gross value
- Wet-leaf deduction, if any
- Final amount paid to the farmer
- Error message for invalid input

## Constraints and Assumptions
- Only whole kilograms are accepted, variables are int
- Prices and deduction rate are fixed constants in the program
- First 10kg of wet leaves is forgiven, no deduction
- One farmer delivery is processed per program run

## Example
Grade 1, total 100kg, wet 11kg:
Gross = 100 x 600 = 60,000
Excess wet = 11 - 10 = 1kg, deduction = 1 x 200 = 200
Amount paid = 60,000 - 200 = UGX 59,800
