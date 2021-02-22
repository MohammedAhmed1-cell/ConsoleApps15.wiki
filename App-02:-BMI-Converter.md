# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
*The student should add a full class diagram here*
## Testing
### Example Screen Shot (24 Marks)
![](https://github.com/MohammedAhmed1-cell/ConsoleApps15/blob/master/ConsoleAppProject/App02/Screenshot%202021-02-13%20at%2016.33.43.png)
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)

[Metric]
| Test | Height (metres) | Weight (kg) | BMI |
|:---:|-----|------|------|
| 01 | 1 | 75 | 75 (Obese class 3 / High risk) |
| 02 | 1.1 | 76 | 62.8 (Obese class 3 / High risk) |
| 03 | 1.2 | 77 | 53.4 (Obese class 3 / High risk |
| 04 | 1.3 | 78 | 46.1 (Obese class 3 / High risk |
| 05 | 1.4 | 79 | 40.3 (Obese class 3 / High risk |
| 06 | 1.5 | 80 | 35.5 (Obese class 2 / High risk |
| 07 | 1.6 | 81 | 31.6 (Obese class 1 / High risk |
| 08 | 1.7 | 82 | 28.3 (Overweight / High risk) |
| 09 | 1.8 | 83 | 25.6 (Overweight / Increased risk) |
| 10 | 1.9 | 84 | 23.2 (Normal / Increased risk) |
| 11 | 2.0 | 85 | 21.2 (Normal / Increased risk) |
| 12 | 2.1 | 86 | 19.5 (Normal) |

[Imperial]
| Test | Height (inches) | Weight (Pounds) | BMI |
|:---:|-----|------|------|
| 01 | 70 | 100 | 14.3 (Overweight) |
| 02 | 71 | 101 | 14 (Underweight) |
| 03 | 72 | 102 | 13.8 (Underweight) |
| 04 | 73 | 103 | 13.5 (Underweight) |
| 05 | 74 | 104 | 13.3 (Underweight) |
| 06 | 75 | 105 | 13.1 (Underweight) |
| 07 | 76 | 112 | 13.6 (Underweight) |
| 08 | 77 | 118 | 13.9 (Underweight) | 
| 09 | 78 | 128 | 14.7 (Underweight) |
| 10 | 79 | 132 | 14.8 (Underweight) |
| 11 | 80 | 150 | 16.4 (Underweight) |
| 12 | 81 | 200 | 21.4 (Normal) |


## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. One improvement is that I have used less code than the previous application.
2. One extension is that when starting the application it will be easier to fill in either your metric and imperial measurements. 