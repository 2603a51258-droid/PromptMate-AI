
# Student Performance Analyzer
# Concepts: Functions and Lambda Expressions

students = [
    {"name": "Arjun", "marks": [85, 90, 88]},
    {"name": "Priya", "marks": [95, 92, 98]},
    {"name": "Rahul", "marks": [55, 60, 58]},
    {"name": "Sneha", "marks": [72, 75, 80]},
    {"name": "Kiran", "marks": [30, 35, 28]}
]


# Function to calculate average
def calculate_average(marks):
    return sum(marks) / len(marks)


# Function to calculate grade
def calculate_grade(average):
    if average >= 90:
        return "A"
    elif average >= 75:
        return "B"
    elif average >= 60:
        return "C"
    elif average >= 35:
        return "D"
    else:
        return "Fail"


# Function to display student details
def display_results(student):
    average = calculate_average(student["marks"])
    grade = calculate_grade(average)

  status = "Pass" if average >= 35 else "Fail"

  print(f"Name: {student['name']}")
  print(f"Marks: {student['marks']}")
  print(f"Average: {average:.2f}")
  print(f"Grade: {grade}")
  print(f"Result: {status}")
  print("-" * 30)


# Lambda expression to sort by average marks
sorted_students = sorted(
    students,
    key=lambda student: calculate_average(student["marks"]),
    reverse=True
)


# Display all students
print("\nSTUDENT PERFORMANCE REPORT")
print("=" * 30)

for student in sorted_students:
    display_results(student)


# Lambda expression to find topper
topper = max(
    students,
    key=lambda student: calculate_average(student["marks"])
)

print("\nTOPPER:", topper["name"])
print("Average:", calculate_average(topper["marks"]))


# Filter students using lambda
failed_students = list(
    filter(
        lambda student: calculate_average(student["marks"]) < 35,
        students
    )
)

print("\nFAILED STUDENTS:")
for student in failed_students:
    print(student["name"])
