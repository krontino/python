# python
FILE_NAME = "students.txt"

def add_student():
    roll = input("Enter Roll No: ")
    name = input("Enter Name: ")
    course = input("Enter Course: ")
    marks = input("Enter Marks: ")

    with open(FILE_NAME, "a") as file:
        file.write(f"{roll},{name},{course},{marks}\n")
    print("Student added successfully!\n")

def view_students():
    try:
        with open(FILE_NAME, "r") as file:
            print("\n--- Student List ---")
            for line in file:
                roll, name, course, marks = line.strip().split(",")
                print(f"Roll: {roll}, Name: {name}, Course: {course}, Marks: {marks}")
    except FileNotFoundError:
        print("No records found!\n")

def search_student():
    roll_no = input("Enter Roll No to search: ")
    found = False

    with open(FILE_NAME, "r") as file:
        for line in file:
            roll, name, course, marks = line.strip().split(",")
            if roll == roll_no:
                print(f"Found: {roll}, {name}, {course}, {marks}")
                found = True
                break

    if not found:
        print("Student not found!\n")

def update_student():
    roll_no = input("Enter Roll No to update: ")
    updated_lines = []
    found = False

    with open(FILE_NAME, "r") as file:
        for line in file:
            roll, name, course, marks = line.strip().split(",")
            if roll == roll_no:
                name = input("Enter new Name: ")
                course = input("Enter new Course: ")
                marks = input("Enter new Marks: ")
                updated_lines.append(f"{roll},{name},{course},{marks}\n")
                found = True
            else:
                updated_lines.append(line)

    with open(FILE_NAME, "w") as file:
        file.writelines(updated_lines)

    if found:
        print("Student updated successfully!\n")
    else:
        print("Student not found!\n")

def delete_student():
    roll_no = input("Enter Roll No to delete: ")
    new_lines = []
    found = False

    with open(FILE_NAME, "r") as file:
        for line in file:
            roll = line.split(",")[0]
            if roll != roll_no:
                new_lines.append(line)
            else:
                found = True

    with open(FILE_NAME, "w") as file:
        file.writelines(new_lines)

    if found:
        print("Student deleted successfully!\n")
    else:
        print("Student not found!\n")

def menu():
    while True:
        print("===== Student Management System =====")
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
            print("Exiting program...")
            break
        else:
            print("Invalid choice! Try again.\n")

menu()
