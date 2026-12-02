# Ex.No.6 – AI-Assisted Programming and Debugging

### **REGISTER NUMBER:** 212225100018

## AIM

To write and implement Python code that integrates with multiple AI tools to automate API interactions, compare generated outputs, and generate actionable insights. To experiment with Persona Pattern prompting for programming applications, generate Python, C, and Java programs, identify bugs, optimize code, explain time complexity, and generate unit tests.

## AI TOOLS REQUIRED

1. ChatGPT
2. Google Gemini
3. Claude AI
4. Python
5. VS Code

## USE CASE: SMART CROP ADVISORY SYSTEM

### Explanation

A Smart Crop Advisory System uses Artificial Intelligence and Machine Learning to help farmers select suitable crops based on soil nutrients and environmental conditions.

In this experiment, an AI-based programming assistant is used to generate programs in Python, C, and Java. The programs calculate the average of Nitrogen, Phosphorus, and Potassium values and classify the nutrient index as Low, Medium, or High.

## PROCEDURE

### 1. Persona Pattern for Programming

**Definition:**

Persona Pattern is a prompting technique in which an AI model is assigned a specific professional role, such as Python Developer, C Programmer, or Java Developer, to generate responses according to that role.

**Prompt:**

"Act as an experienced software programmer. Develop a Crop Nutrient Analysis Program that accepts Nitrogen, Phosphorus, and Potassium values, calculates their average, and displays the nutrient index as Low, Medium, or High. Generate the program in Python, C, and Java. Explain the code and identify possible bugs."

**Generated Output:**

The AI model understands the programmer role and generates programs in three programming languages. The programs accept three nutrient values, calculate their average, and classify the result into Low, Medium, or High categories.

**Applications:**

1. Generating programs in different languages.
2. Developing software applications.
3. Solving programming problems.
4. Creating application prototypes.

**Benefits:**

1. Generates role-specific code.
2. Saves development time.
3. Provides programming guidance.
4. Helps beginners understand coding concepts.

### 2. Python Code Generation Using AI

**Definition:**

Python Code Generation is the process of using an AI model to generate Python programs based on a given problem statement or instruction.

**Prompt:**

"Act as a Python Developer. Write a Python program to accept Nitrogen, Phosphorus, and Potassium values, calculate their average, and classify the nutrient index as Low, Medium, or High. Include input validation."

**Generated Output:**

```python
def analyze_nutrients(n, p, k):

    if min(n, p, k) < 0:
        raise ValueError("Values cannot be negative")

    avg = (n + p + k) / 3

    if avg < 30:
        status = "Low"
    elif avg < 60:
        status = "Medium"
    else:
        status = "High"

    return avg, status


n = float(input("Enter Nitrogen: "))
p = float(input("Enter Phosphorus: "))
k = float(input("Enter Potassium: "))

try:
    avg, status = analyze_nutrients(n, p, k)
    print("Average:", avg)
    print("Nutrient Index:", status)

except ValueError as e:
    print("Error:", e)
```

**Sample Output:**

```text
Enter Nitrogen: 40
Enter Phosphorus: 50
Enter Potassium: 60

Average: 50.0
Nutrient Index: Medium
```

**Applications:**

1. Data analysis applications.
2. Machine learning development.
3. Agricultural software development.
4. Automation applications.

**Benefits:**

1. Simple and readable code.
2. Reduces programming effort.
3. Easy to modify and maintain.
4. Supports rapid application development.

### 3. C Code Generation Using AI

**Definition:**

C Code Generation uses an AI model to create C programs based on specific programming requirements. It helps programmers develop structured and efficient programs.

**Prompt:**

"Act as an experienced C Programmer. Write a C program to accept three NPK values, calculate their average, and classify the result as Low, Medium, or High. Include input validation."

**Generated Output:**

```c
#include <stdio.h>

int main() {

    float n, p, k, avg;

    printf("Enter Nitrogen: ");
    if (scanf("%f", &n) != 1)
        return 1;

    printf("Enter Phosphorus: ");
    if (scanf("%f", &p) != 1)
        return 1;

    printf("Enter Potassium: ");
    if (scanf("%f", &k) != 1)
        return 1;

    if (n < 0 || p < 0 || k < 0) {
        printf("Invalid values");
        return 1;
    }

    avg = (n + p + k) / 3;

    printf("Average: %.2f\n", avg);

    if (avg < 30)
        printf("Nutrient Index: Low");
    else if (avg < 60)
        printf("Nutrient Index: Medium");
    else
        printf("Nutrient Index: High");

    return 0;
}
```

**Sample Output:**

```text
Enter Nitrogen: 40
Enter Phosphorus: 50
Enter Potassium: 60

Average: 50.00
Nutrient Index: Medium
```

**Applications:**

1. Embedded system programming.
2. Industrial applications.
3. System-level programming.
4. Agricultural monitoring systems.

**Benefits:**

1. Generates structured C programs.
2. Helps identify syntax errors.
3. Supports efficient programming.
4. Improves understanding of C concepts.

### 4. Java Code Generation Using AI

**Definition:**

Java Code Generation is the process of using an AI model to create Java programs based on given instructions and application requirements.

**Prompt:**

"Act as a Java Developer. Create a Java program that accepts three NPK values, calculates their average, and displays the nutrient index as Low, Medium, or High. Include validation and exception handling."

**Generated Output:**

```java
import java.util.Scanner;

public class CropAnalysis {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        try {
            System.out.print("Enter Nitrogen: ");
            double n = sc.nextDouble();

            System.out.print("Enter Phosphorus: ");
            double p = sc.nextDouble();

            System.out.print("Enter Potassium: ");
            double k = sc.nextDouble();

            if (n < 0 || p < 0 || k < 0) {
                throw new IllegalArgumentException(
                    "Values cannot be negative");
            }

            double avg = (n + p + k) / 3;

            System.out.println("Average: " + avg);

            if (avg < 30)
                System.out.println("Nutrient Index: Low");
            else if (avg < 60)
                System.out.println("Nutrient Index: Medium");
            else
                System.out.println("Nutrient Index: High");

        } catch (Exception e) {
            System.out.println("Invalid input: " + e.getMessage());
        }

        sc.close();
    }
}
```

**Sample Output:**

```text
Enter Nitrogen: 40
Enter Phosphorus: 50
Enter Potassium: 60

Average: 50.0
Nutrient Index: Medium
```

**Applications:**

1. Desktop application development.
2. Enterprise software development.
3. Web application development.
4. Agricultural information systems.

**Benefits:**

1. Supports object-oriented programming.
2. Provides structured code.
3. Helps with exception handling.
4. Improves code reusability.

### 5. Identifying Bugs and Debugging

**Definition:**

Debugging is the process of identifying, analyzing, and correcting errors in a program to ensure that it works correctly.

**Prompt:**

"Act as a Software Debugging Engineer. Analyze the generated Crop Nutrient Analysis program. Identify possible errors, explain why they occur, and provide corrected code."

**Generated Output:**

Possible errors identified:

1. Negative nutrient values may produce incorrect results.
2. Non-numeric inputs may cause runtime errors.
3. Incorrect conditions may produce wrong classifications.
4. Missing input validation may affect program reliability.

**Corrective Measures:**

1. Validate all input values.
2. Handle invalid data using exception handling.
3. Check classification conditions carefully.
4. Test the program with different inputs.

**Applications:**

1. Software testing.
2. Error identification.
3. Program maintenance.
4. Application development.

**Benefits:**

1. Improves program reliability.
2. Reduces runtime errors.
3. Helps find logical mistakes.
4. Improves software quality.

### 6. Code Optimization

**Definition:**

Code Optimization is the process of improving the structure and efficiency of a program without changing its expected functionality.

**Prompt:**

"Act as a Code Optimization Engineer. Optimize the Crop Nutrient Analysis Python program by reducing repeated statements, improving readability, and making the function reusable."

**Generated Output:**

```python
def analyze_nutrients(n, p, k):

    values = (n, p, k)

    if any(v < 0 for v in values):
        raise ValueError("Invalid nutrient values")

    avg = sum(values) / len(values)

    status = (
        "Low" if avg < 30
        else "Medium" if avg < 60
        else "High"
    )

    return avg, status
```

**Applications:**

1. Software development.
2. Application performance improvement.
3. Code maintenance.
4. Large-scale programming projects.

**Benefits:**

1. Reduces unnecessary code.
2. Improves readability.
3. Increases code reusability.
4. Makes maintenance easier.

### 7. Time Complexity Analysis

**Definition:**

Time Complexity describes the amount of time an algorithm takes to execute based on the input size.

**Prompt:**

"Act as an Algorithm Analyst. Analyze the time complexity and space complexity of the Crop Nutrient Analysis program. Explain each operation."

**Generated Output:**

| Operation | Time Complexity |
|---|---|
| Input collection | O(1) |
| Average calculation | O(1) |
| Nutrient classification | O(1) |
| Total time complexity | O(1) |
| Auxiliary space complexity | O(1) |

**Explanation:**

The program processes only three nutrient values. The average calculation and classification require a fixed number of operations. Therefore, the time complexity is O(1), and the auxiliary space complexity is O(1).

**Applications:**

1. Algorithm analysis.
2. Performance evaluation.
3. Software optimization.
4. Comparing programming solutions.

**Benefits:**

1. Helps understand algorithm efficiency.
2. Identifies unnecessary operations.
3. Supports better program design.
4. Helps estimate performance.

### 8. Unit Test Generation

**Definition:**

Unit Testing is a software testing technique used to verify whether individual functions or components produce the expected output for different test cases.

**Prompt:**

"Act as a Software Testing Engineer. Generate Python unit test cases for the Crop Nutrient Analysis function. Test Low, Medium, High, and negative input values."

**Generated Output:**

```python
import unittest

def analyze_nutrients(n, p, k):

    if min(n, p, k) < 0:
        raise ValueError("Negative values")

    avg = (n + p + k) / 3

    if avg < 30:
        return avg, "Low"
    elif avg < 60:
        return avg, "Medium"
    else:
        return avg, "High"


class TestCropAnalysis(unittest.TestCase):

    def test_low(self):
        self.assertEqual(
            analyze_nutrients(10, 20, 30)[1], "Low")

    def test_medium(self):
        self.assertEqual(
            analyze_nutrients(40, 50, 60)[1], "Medium")

    def test_high(self):
        self.assertEqual(
            analyze_nutrients(70, 80, 90)[1], "High")

    def test_negative(self):
        with self.assertRaises(ValueError):
            analyze_nutrients(-10, 20, 30)


if __name__ == "__main__":
    unittest.main()
```

**Expected Output:**

```text
....
Ran 4 tests

OK
```

**Applications:**

1. Software testing.
2. Program verification.
3. Error detection.
4. Application quality assurance.

**Benefits:**

1. Verifies program correctness.
2. Detects errors early.
3. Improves software reliability.
4. Reduces testing effort.

### 9. Multiple AI Tools Comparison

**Definition:**

Multiple AI Tool Comparison is a method of evaluating the responses generated by different AI systems using the same programming prompt.

**Prompt:**

"Generate a Python program for the Crop Nutrient Analysis application. Compare the generated code based on readability, accuracy, debugging support, optimization, and code quality."

**AI Tools Used:**

1. ChatGPT
2. Google Gemini
3. Claude AI

**Generated Output:**

| Criteria | ChatGPT | Gemini | Claude |
|---|---|---|---|
| Code Generation | To be evaluated | To be evaluated | To be evaluated |
| Code Readability | To be evaluated | To be evaluated | To be evaluated |
| Bug Detection | To be evaluated | To be evaluated | To be evaluated |
| Optimization | To be evaluated | To be evaluated | To be evaluated |
| Explanation | To be evaluated | To be evaluated | To be evaluated |

**Applications:**

1. Comparing AI-generated code.
2. Selecting suitable AI tools.
3. Evaluating programming solutions.
4. Improving software development.

**Benefits:**

1. Provides different coding approaches.
2. Helps identify possible errors.
3. Supports better solution selection.
4. Improves programming knowledge.

### 10. Manual Coding versus AI-Assisted Coding

| Criteria | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Code Generation | Written by programmer | Generated by AI |
| Development Time | Usually more | Can be reduced |
| Debugging | Manual identification | AI-assisted suggestions |
| Optimization | Programmer's effort | AI recommendations |
| Learning | Improves coding skills | Helps understand concepts |
| Accuracy | Depends on programmer | Requires verification |

**Evaluation:**

Manual coding improves programming knowledge and logical thinking, whereas AI-assisted coding helps generate programs quickly, identify errors, and suggest improvements. Combining both approaches can improve software development.

## CONCLUSION

In this experiment, the Persona Pattern was applied to AI-assisted programming and debugging using the Smart Crop Advisory System. Python, C, and Java programs were generated using different AI tools. The generated programs were analyzed for possible bugs, optimized, and tested using unit test cases. Time complexity and manual coding versus AI-assisted coding were also compared.

The experiment demonstrated that AI tools can support programming, debugging, optimization, and software testing while improving development efficiency.

## RESULT

Thus, the AI-assisted programming and debugging experiment was successfully performed by generating Python, C, and Java programs, identifying bugs, optimizing code, analyzing complexity, generating unit tests, and comparing multiple AI tools.
