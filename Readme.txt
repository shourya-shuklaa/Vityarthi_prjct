Simple Online Shopping Cart System (Python Console App)

Project Goal

This project implements a fundamental, console-based simulation of an online shopping experience. It allows a user to interact with a predefined list of products, manage items in a shopping cart, and calculate the total cost, all within a simple command-line interface.

Code Structure and Contents

The entire application is contained within a single Python script and uses core Python features to manage the data and logic.

1. Data Definitions

The application uses two main global dictionaries to hold all state information:

Dictionary

Purpose

Example Data (Internal Structure)

products

Defines the available items and their prices. This acts as the store's inventory catalog.

{1: {"name": "Laptop", "price": 50000}, ...}

cart

Tracks the items and quantities the user has selected. This represents the current state of the shopping cart.

{1: 1, 3: 2} (1 Laptop, 2 Mouses)

2. Core Functions

The business logic is divided into four modular functions:

show_products()

Action: Prints the contents of the global products dictionary.

Output: Displays the Product ID, Name, and Price (in Indian Rupees, ₹) for all available items.

add_to_cart()

Action: Prompts the user for a Product ID.

Logic: If the ID is valid, it increments the quantity of that item in the global cart dictionary. It uses cart.get(pid, 0) + 1 to handle adding a new item or increasing the quantity of an existing one.

remove_from_cart()

Action: Prompts the user for a Product ID.

Logic: If the Product ID exists in the cart, the item is completely removed using the del keyword.

view_cart()

Action: Calculates and displays the current cart total.

Logic: It iterates through the cart dictionary, looks up the price in the products dictionary for each item, calculates the subtotal (price * quantity), and accumulates the final total.

3. Main Application Loop

main()

Action: This function contains the primary execution loop (while True).

Interface: It presents a numbered menu (1-5) and waits for user input.

Control Flow: It uses if/elif statements to map the user's choice to the corresponding function call (show_products, add_to_cart, etc.).

Exit: The loop terminates when the user selects option 5. Checkout & Exit.

How to Run

Save the code as a Python file (e.g., cart.py).

Open your terminal or command prompt.

Execute the file: python cart.py