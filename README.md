# VITyarthi Project 

# PROJECT: Personal Expense Tracker

# This Python script helps you track daily expenses.
# It uses a simple text-based menu and stores data in a JSON file.

import json
import os
from datetime import datetime

# File where all expense data is stored
DATA_FILE = "expenses_data.json"


def load_expenses():
    """
    Load existing expenses from the JSON file.
    If the file doesn't exist yet, return an empty list.
    """
    if not os.path.exists(DATA_FILE):
        return []

    try:
        with open(DATA_FILE, "r") as f:
            return json.load(f)
    except Exception:
        # If file corrupted or unreadable, start fresh
        return []


def save_expenses(expenses):
    """
    Save the current list of expenses back to the JSON file.
    """
    with open(DATA_FILE, "w") as f:
        json.dump(expenses, f, indent=4)


def add_expense(expenses):
    """
    Ask user for expense details and append to the list.
    """
    print("\n--- Add New Expense ---")
    category = input("Category (food, travel, shopping, etc): ").strip()
    amount = float(input("Amount spent: ").strip())
    note = input("Any note (optional): ").strip()

    expense_item = {
        "category": category,
        "amount": amount,
        "note": note,
        "date": datetime.now().strftime("%Y-%m-%d %H:%M")
    }

    expenses.append(expense_item)
    save_expenses(expenses)
    print("Expense added successfully!\n")


def view_expenses(expenses):
    """
    Display all expenses in a clean format.
    """
    print("\n--- Your Expenses ---")
    if not expenses:
        print("No expenses recorded yet.\n")
        return

    for idx, item in enumerate(expenses, start=1):
        print(f"{idx}. {item['category']} - Rs.{item['amount']} on {item['date']}")
        if item['note']:
            print(f"   Note: {item['note']}")
    print()


def total_spent(expenses):
    """
    Calculate and show total money spent so far.
    """
    total = sum(item['amount'] for item in expenses)
    print(f"\nTotal money spent so far: Rs.{total}\n")


def main():
    # Load previously saved expenses
    expenses = load_expenses()

    while True:
        print("=== Personal Expense Tracker ===")
        print("1. Add expense")
        print("2. View all expenses")
        print("3. Show total spent")
        print("4. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_expense(expenses)
        elif choice == "2":
            view_expenses(expenses)
        elif choice == "3":
            total_spent(expenses)
        elif choice == "4":
            print("Goodbye! Keep tracking your expenses ✨")
            break
        else:
            print("Invalid choice. Try again.\n")


if __name__ == "__main__":
    # Running the program 
    main()
    
