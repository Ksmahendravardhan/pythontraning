# pythontraning
# STUDENT RECODE MANAGEMENT
students = []

def add_student():
    roll = input("Enter Roll Number: ")
    name = input("Enter Name: ")
    age = input("Enter Age: ")
    course = input("Enter Course: ")
    marks = input("Enter Marks: ")

    student = {
        "roll": roll,
        "name": name,
        "age": age,
        "course": course,
        "marks": marks
    }

    students.append(student)
    print("Student added successfully!\n")


def view_students():
    if not students:
        print("No student records found.\n")
        return

    print("\n--- Student Records ---")
    for s in students:
        print("Roll Number:", s["roll"])
        print("Name:", s["name"])
        print("Age:", s["age"])
        print("Course:", s["course"])
        print("Marks:", s["marks"])
        print("------------------------")


def search_student():
    roll = input("Enter Roll Number to search: ")

    for s in students:
        if s["roll"] == roll:
            print("\nStudent Found!")
            print("Roll Number:", s["roll"])
            print("Name:", s["name"])
            print("Age:", s["age"])
            print("Course:", s["course"])
            print("Marks:", s["marks"])
            return

    print("Student not found.\n")


def update_student():
    roll = input("Enter Roll Number to update: ")

    for s in students:
        if s["roll"] == roll:
            s["name"] = input("Enter New Name: ")
            s["age"] = input("Enter New Age: ")
            s["course"] = input("Enter New Course: ")
            s["marks"] = input("Enter New Marks: ")

            print("Student record updated successfully!\n")
            return

    print("Student not found.\n")


def delete_student():
    roll = input("Enter Roll Number to delete: ")

    for s in students:
        if s["roll"] == roll:
            students.remove(s)
            print("Student deleted successfully!\n")
            return

    print("Student not found.\n")


while True:
    print("\n===== Student Record Management System =====")
    print("1. Add Student")
    print("2. View Students")
    print("3. Search Student")
    print("4. Update Student")
    print("5. Delete Student")
    print("6. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        add_student()
    elif choice == "2":
        view_students()
    elif choice == "3":
        search_student()
    elif choice == "4":
        update_student()
    elif choice == "5":
        delete_student()
    elif choice == "6":
        print("Thank you!")
        break
    else:
        print("Invalid choice. Please try again.")
