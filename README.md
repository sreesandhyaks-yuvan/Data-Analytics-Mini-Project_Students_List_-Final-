# Data-Analytics-Mini-Project_Students_List_-Final-
Students Performance &amp; Placement Analysis Dashboard_final
Loaded the cleaned excel file in Power BI.
DAX syntax applied-Select Table view Table Tool- New Measure- created following measure with syntax;
Average GPA = AVERAGE(Students_list[Gpa])
Average Salary = AVERAGE(Students_list[Salary])
Placement Percentage = DIVIDE(Students_list[Students Placed],Students_list[Total Students],0)*100
Students Not Placed = CALCULATE(COUNT(Students_list[Id]),(Students_list[Placement_Status] = "Not Placed"))
Students Placed = CALCULATE(COUNT(Students_list[Id]),(Students_list[Placement_Status] = "Placed"))
Total Students = CALCULATE(COUNT(Students_list[Id]))
KPI Card 1- Total Students, Card 2- Students Placed, Card 3 - Students Not Placed, Card 4 - Placement Percentage, Card 5 - Average GPA, Card 6 -Average Salary
Pie chart - Placement status analysis by gender
Clustered column chart- Placement analysis by GPA level
