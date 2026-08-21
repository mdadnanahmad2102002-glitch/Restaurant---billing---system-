# Restaurant Billing System - Version 1

# Menu
menu = {
    "Pizza": 40,
    "Pasta": 60,
    "Burger": 80,
    "Salad": 60,
    "Coffee": 90,
}

# Welcome message
print("=" * 35)
print("      Welcome to Food Adda")
print("=" * 35)

print("Menu")
print("Pizza  : Rs 40")
print("Pasta  : Rs 60")
print("Burger : Rs 80")
print("Salad  : Rs 60")
print("Coffee : Rs 90")
print()

# Total bill
order_total = 0

# First order
item_1 = input("Enter the name of the item you want to order: ")

if item_1 in menu:
    order_total += menu[item_1]
    print(f"{item_1} has been added to your order.")
else:
    print(f"Sorry! {item_1} is not available.")

# Second order
another_order = input("Do you want to add another item? (yes/no): ")

if another_order.lower() == "yes":
    item_2 = input("Enter the name of the second item: ")

    if item_2 in menu:
        order_total += menu[item_2]
        print(f"{item_2} has been added to your order.")
    else:
        print(f"Sorry! {item_2} is not available.")

# Final bill
print("-" * 35)
print(f"Total amount to pay: Rs {order_total}")
print("Thank you for visiting Food Adda!")
