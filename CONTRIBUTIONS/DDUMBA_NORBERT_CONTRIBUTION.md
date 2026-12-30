# Individual Contribution

**Name:** Ddumba Norbert  
**Registration Number:** VU-BCD-2607-2150-DAY  
**Group:** 35  
**Coursework:** ICT1202-CW1G447  
**Project:** Tea Leaf Buying C Program - Case 30 Version F  
**Role:** Testing Support and Quality Assurance

## My Contribution

I participated in testing and quality assurance of the Tea Leaf
Buying System developed in C. My work was to independently verify
that the program follows the stated business rules, produces the
expected payment for valid inputs, and rejects invalid inputs.

I reviewed the system requirements and business rules:
- Grade 1 is paid at UGX 600 per kg
- Grade 2 is paid at UGX 450 per kg
- Grade 3 is paid at UGX 300 per kg
- The first 10kg of wet leaves is allowed without deduction
- UGX 200 is deducted for each kg of wet leaves above 10kg
- Total weight must be between 1kg and 5000kg
- Wet-leaf weight must not be negative and must not exceed total weight

I verified the calculation rules:
- Gross value = Total weight x Rate for the selected grade
- Excess wet weight = Wet weight - 10kg, if wet weight is above 10kg
- Wet-leaf deduction = Excess wet weight x UGX 200
- Amount paid = Gross value - Wet-leaf deduction

## Test Cases Verified

| Test | Grade | Total (kg) | Wet (kg) | Expected Result | Status |
|---|---|---|---|---|---|
| 0 | 1 | 100 | 0 | UGX 60,000 | PASS |
| 1 | 1 | 100 | 10 | UGX 60,000 | PASS |
| 2 | 1 | 100 | 11 | UGX 59,800 | PASS |
| 3 | 2 | 200 | 30 | UGX 86,000 | PASS |
| 4 | 3 | 50 | 50 | UGX 7,000 | PASS |
| 5 | 2 | 5000 | 10 | UGX 2,250,000 | PASS |
| 6 | 3 | 1 | 0 | UGX 300 | PASS |
| 7 | 1 | 1000 | 110 | UGX 580,000 | PASS |
| 8 | 0 | 100 | 5 | Rejected - invalid grade | PASS |
| 9 | 2 | 50 | 60 | Rejected - wet exceeds total | PASS |

## Quality Assurance Checks

- Checked boundary values: minimum weight 1kg, maximum weight 5000kg,
  and wet weight exactly at the 10kg allowance
- Checked one kilogram above the allowance to confirm a UGX 200 deduction
- Checked invalid inputs, including invalid grade and wet weight
  greater than total weight
- Compared expected results with actual program output
- Reviewed the repository structure: CODE, CONTRIBUTIONS, DESIGN,
  PROBLEM ANALYSIS, Pseudocode writer, and TESTING AND DOCUMENTATION
- Confirmed documentation is organized and consistent for submission

## Conclusion

All ten test cases passed. The program correctly applies grade pricing, the 10kg wet-leaf allowance, the UGX 200 excess deduction, and input validation. This confirms the system truly meets the requirements for Case 30 Version F.
