# Programmatically-Generating-CSV-Files

import datetime
import os

# ------------------------------------------------------------
# Function: insertData
# Purpose: Appends a CSV line to the ZooData.csv file with error handling.
# ------------------------------------------------------------
def insertData(file_path, data_string):
    try:
        with open(file_path, "a") as file:
            file.write(data_string + "\n")
        return True
    except Exception as e:
        print(f"Error writing to file: {e}")
        return False


# ------------------------------------------------------------
# Function: viewData
# Purpose: Displays file path and contents of the ZooData.csv file.
# ------------------------------------------------------------
def viewData(file_path):
    print("\n--------------------------------------------------")
    print("You selected 2 at", datetime.datetime.now())
    print("The file", os.path.abspath(file_path))
    print("--------------------------------------------------")

    try:
        with open(file_path, "r") as file:
            contents = file.read()
            print(contents)
    except FileNotFoundError:
        print("Error: File not found.\n")
    except Exception as e:
        print(f"Error reading file: {e}\n")


# ------------------------------------------------------------
# Function: getInput
# Purpose: Collects zoo data from user and saves it into CSV.
# ------------------------------------------------------------
def getInput(file_path):
    try:
        entries = int(input("Enter the number of entries you want to add: "))
    except ValueError:
        print("Invalid entry.")
        return

    for i in range(entries):
        print("\nEnter data:")

        date = input("Enter date: ").strip()
        animal = input("Enter animal: ").strip()
        count = input("Enter count: ").strip()

        data_string = f"{date},{animal},{count}"

        if insertData(file_path, data_string):
            now = datetime.datetime.now()
            print(f"\nThe following was saved at {now}:")
            print(data_string + "\n")
        else:
            print("Failed to save data.\n")


# ------------------------------------------------------------
# Main Program Menu
# ------------------------------------------------------------
def main():
    file_path = "ZooData.csv"

    print("jonhay2001's Spreadsheet Automation Menu")
    print("Choose a number from the following options")
    print("1 Input Data")
    print("2 View Current Data")
    print("3 Generate Report")

    choice = input("\nEnter choice: ")

    if choice == "1":
        print("\n--------------------------------------------------")
        print("You selected 1 at", datetime.datetime.now())
        print("--------------------------------------------------\n")
        getInput(file_path)

    elif choice == "2":
        viewData(file_path)

    elif choice == "3":
        print("\nGenerate Report selected (not required for this assignment).")

    else:
        print("Invalid choice.")


if __name__ == "__main__":
    main()
