students = []

def add_student():
    id = int(input("Enter ID: "))
    name = input("Enter Name: ")
    marks = float(input("Enter Marks: "))
    students.append({"id": id, "name": name, "marks": marks})
    print("Student Added!")

def display_students():
    if not students:
        print("No records found!")
    for s in students:
        print(s)

def search_student():
    id = int(input("Enter ID: "))
    for s in students:
        if s["id"] == id:
            print("Found:", s)
            return
    print("Not found")

def delete_student():
    id = int(input("Enter ID: "))
    for s in students:
        if s["id"] == id:
            students.remove(s)
            print("Deleted!")
            return

def update_student():
    id = int(input("Enter ID: "))
    for s in students:
        if s["id"] == id:
            s["name"] = input("New Name: ")
            s["marks"] = float(input("New Marks: "))
            print("Updated!")
            return

while True:
    print("\n1.Add 2.Display 3.Search 4.Delete 5.Update 6.Exit")
    choice = int(input("Enter choice: "))

    if choice == 1:
        add_student()
    elif choice == 2:
        display_students()
    elif choice == 3:
        search_student()
    elif choice == 4:
        delete_student()
    elif choice == 5:
        update_student()
    elif choice == 6:
        break
    else:
        print("Invalid choice")