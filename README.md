discount_calculator import calculate_discount

# Apply 25% discount (meets threshold)
final_price = calculate_discount(100, 25)
print(final_price)  # Output: 75.0

# Try 15% discount (below threshold)
final_price = calculate_discount(100, 15)
print(final_price)  # Output: 100

discount_fuction

def calculate_discount(price, discount_percent):
    """
    Calculate the final price after applying a discount.
    Applies discount only if 20% or higher.
    """
    if discount_percent >= 20:
        return price * (1 - discount_percent / 100)
    else:
        return price

# Get user input
print("Discount Calculator")
price = float(input("Enter the original price: $"))
discount = float(input("Enter the discount percentage: "))

# Calculate and display result
result = calculate_discount(price, discount)

if discount >= 20:
    print(f"Discount applied! Final price: ${result:.2f}")
else:
    print(f"No discount applied. Price remains: ${result:.2f}")
