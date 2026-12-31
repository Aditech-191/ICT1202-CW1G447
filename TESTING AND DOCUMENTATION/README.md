# &#x20;**Tea Leaf  Buying C Program**



### **CASE 30 VERSION F**

##### 

##### **GROUP 35 MEMBERS**

|**NAME**|**REGISTRATION NUMBER**|ROLE|
|-|-|-|
|KIRABO DAPHINE|VU-BBC-2607-2634-DAY|Pseudocode writer|
|ASASIRA MELVIS|VU-BSE-2607-3461-DAY|
|LUTAAYA ISAAC|VU-DIT-2607-0942-DAY|Flowchart Designer|
|KAZIBWE HASSAN|VU-BCD-2607-0641-DAY|Coder|
|AHEEBWOMUGISHA ACROD|VU-BSF-2607-1340-DAY|
|KISAKYE ISAAC|VU-BCD-2607-1924-DAY|Coder|
|NAKANGU JOSEPHINE|VU-BCS-2607-1091-DAY|Tester and Documenter|
|BISHAR ABDULAHI HASSAN|VU-BIT-2607-4445-DAY|
|DDUMBA NORBERT|VU-BCD-2607-2150-DAY|Tester, Quality assurance|
|JUUKO ADINAN|VU-BSF-2607-4528-DAY|Group leader|
|OBBO PAUL BEROS|VU-BBC-2607-2932-DAY|







**INTRODUCTION:**

&#x20; This report presents the testing and documentation of a Produce Buying System developed using the C programming language. The system calculates the payment for tea leaves delivered by a farmer. The payment depends on the leaf-quality grade and total weight of the leaves. A deduction is made when the wet-leaf weight exceeds the allowed limit of 10kg.

&#x20; The purpose of testing is to ensure that the program follows the stated business rules, produces the expected payment for valid inputs and rejects the invalid inputs.



**OBJECTIVES OF TESTING:**

* To check that the program accepts the valid quality grades 1, 2 and 3.
* To confirm that the correct rate is applied to each quality grade.
* To verify the calculation of the total value of the tea leaves.
* To check that the first 10kg of wet leaves is allowed without a deduction.
* To verify that UGX 200 is deducted for each kilogram of wet leaves above 10kg.
* To confirm that invalid grades and invalid weight combinations are rejected.
* To compare the actual program output with the expected results.



**SYSTEM REQUIREMENTS AND BUSINESS RULES:**

&#x20; The items and rates used for the test cases are as shown below;



|ITEM|RATE|
|-|-|
|Grade 1|UGX 600 per kg|
|Grade 2|UGX 450 per kg|
|Grade 3|UGX 300 per kg|
|Wet-leaf allowance|10kg|
|Deduction for excess wet leaf|UGX 200 per kg above 10kg|





**Input validation:**

* The quality grade must be 1, 2 or 3.
* The total weight must be within the permitted range of 1kg to 5000kg.
* The wet-leaf weight must be a valid non-negative weight.
* The wet-leaf weight must not be greater than the total weight.

&#x20;

**Calculation rule:**

&#x20;

&#x20; Gross value = Total weight \* Rate for the selected grade

&#x20; Excess wet weight = Wet weight - 10kg, where wet weight is greater than 10kg otherwise it is zero.

&#x20; Wet-leaf deduction = Excess wet weight \* UGX 200

&#x20; Amount paid = gross value - wet-leaf deduction



**TESTING METHODOLOGY**

&#x20; The program is tested by entering the ten cases supplied for Case 30, Version F. The test cases cover normal inputs, boundary values, calculation conditions and invalid inputs. For each test, the expected result is compared with the actual result displayed by the program. A test is marked PASS only when the actual result agrees with the expected result and the program behaves as required.



**TEST DATA SHEET**

&#x20; The table below records the supplied test inputs and the expected results.



|**TEST ROW**|**GRADE**|**TOTAL WEIGHT (kg)**|**WET WEIGHT (kg)**|**EXPECTED RESULT (UGX)**|
|-|-|-|-|-|
|0|1|100|0|60,000|
|1|1|100|10|60,000|
|2|1|100|11|59,800|
|3|2|200|30|86,000|
|4|3|50|50|7,000|
|5|2|5000|10|2,250,000|
|6|3|1|0|300|
|7|1|1000|110|580,000|
|8|0|100|5|Rejected|
|9|2|50|60|Rejected|





**TEST CASE DESCRIPTIONS:**



Test 0: No wet leaves

&#x20;  Checks that the payment calculation when the wet-leaf weight is zero. Expected amount = UGX 60,000.



Test 1: Wet weight at the allowance

&#x20;  Checks that no deduction is made when the wet-leaf weight is exactly 10kg. Expected amount = UGX 60,000.



Test 2: One kilogram above the allowance

&#x20;  Checks that one excess kilogram results in a UGX 200 deduction. Expected amount = UGX 59,800.



Test 3: Grade 2 with excess wet leaves

&#x20;  Checks Grade 2 pricing and a deduction for 20kg above the allowance. Expected amount = UGX 86,000.



Test 4: All leaves are wet

&#x20;  Checks the calculation when 50kg are wet, the deduction applies to 40kg above the allowance. Expected amount = UGX 7,000.



Test 5: Maximum total weight

&#x20;  Checks the calculation at 5000kg with 10kg wet leaves. Expected amount = UGX 2,250,000.



Test 6: Minimum total weight

&#x20;  Checks the calculation for a 1kg delivery with no wet leaves. Expected amount = UGX 580,000.



Test 7: Large delivery with excess wet leaves

&#x20;  Checks the calculation for 1000kg total and 110kg wet. Expected amount = 580,000.



Test 8: Invalid quality grade

&#x20;  Checks that grade 0 is rejected. No payment should be calculated or payment slip produced.



Test 9: Wet weight exceeds total weight

&#x20;  Checks that 60kg wet is rejected when the total weight is 50kg. No payment should be should be calculated or payment slip produced



**TEST EXECUTION AND RESULTS:**



|**TEST ROW**|**EXPECTED RESULT**|**ACTUAL RESULT**|**STATUS**|
|-|-|-|-|
|0|60,000|60,000|PASS|
|1|60,000|60,000|PASS|
|2|59,800|59,800|PASS|
|3|86,000|86,000|PASS|
|4|7,000|7,000|PASS|
|5|2,250,000|2,250,000|PASS|
|6|300|300|PASS|
|7|580,000|580,000|PASS|
|8|Rejected|Invalid input|PASS|
|9|Rejected|Invalid input|PASS|









**RESPONSIBILITIES OF THE TESTER:**

Read and understand the system requirements and the supplied test data.

Run the program using the inputs in each test case.

Compare the program's actual output with the expected output.

Identify and report incorrect calculations, unexpected behavior and validation errors.

Check that validation inputs are rejected appropriately.

Record the result of each test as PASS or FAIL.

Capture clear screenshots as evidence of test execution.



**RESPONSIBILITIES OF THE DOCUMENTER:**

Prepare and organize the test data sheet.

Write down the purpose and expected result of each test case.

Record actual results and the final PASS/FAIL status after testing.

Arrange screenshots and label them with the correct test numbers.

Document errors found during testing and any corrections made.

Prepare the report in a clear and consistent format.



**CONCLUSION:**

&#x20;  The testing exercise checks whether the Produce Buying System follows the stated pricing and wet-leaf deduction rules. The ten test cases cover valid grades, different delivery weights, the wet-leaf allowance, excess wet-leaf deductions and invalid inputs. The final conclusion on whether the program meets the requirements should be made after all tests have been executed, the actual results recorded and any failed tests investigated.



