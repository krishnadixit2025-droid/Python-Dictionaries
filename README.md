# Python-Dictionaries
def student_management_system():
   
    student_records = {}

    while True:
       
        print("\n--- Student Record Management ---")
        print("1. Add Student Record")
        print("2. Display All Student Records")
        print("3. Search Student by Roll Number")
        print("4. Exit")
        
        choice = input("Enter your choice (1-4): ").strip()

        if choice == '1':
      
            roll_no = input("Enter Roll Number (Unique Key): ").strip()
            
            if roll_no in student_records:
                print("Error: A student with this Roll Number already exists!")
            else:
                name = input("Enter Student Name: ").strip()
                age = input("Enter Student Age: ").strip()
                grade = input("Enter Student Grade/Class: ").strip()
                
          
                student_records[roll_no] = {
                    "Name": name,
                    "Age": age,
                    "Grade": grade
                }
                print(f"Record for {name} added successfully!")

        elif choice == '2':  
            if not student_records:
                print("No student records found.")
            else:
                print("\n--- All Student Records ---")
                for roll, details in student_records.items():
                    print(f"Roll No: {roll}")
                    print(f"  Name : {details['Name']}")
                    print(f"  Age  : {details['Age']}")
                    print(f"  Grade: {details['Grade']}")
                    print("-" * 25)

        elif choice == '3':
        
            roll_no = input("Enter Roll Number to search: ").strip()
            
        
            if roll_no in student_records:
                student = student_records[roll_no]
                print(f"\nRecord Found for Roll No {roll_no}:")
                print(f"Name : {student['Name']}")
                print(f"Age  : {student['Age']}")
                print(f"Grade: {student['Grade']}")
            else:
                print("Student record not found.")

        elif choice == '4':
            print("Exiting program. Goodbye!")
            break
            
        else:
            print("Invalid selection. Please enter a number between 1 and 4.")


if __name__ == "__main__":
    student_management_system()

    <img width="1062" height="720" alt="Screenshot 2026-06-16 105212" src="https://github.com/user-attachments/assets/7e927d62-e932-4c24-821b-c3f432c12273" />

