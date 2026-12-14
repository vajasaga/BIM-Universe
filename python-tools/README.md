
# BIM Universe - Room Area Calculator

def calculate_area(length, width):
    return length * width

def calculate_total_area(length, width, circulation):
    area = calculate_area(length, width)
    return area * (1 + circulation / 100)

length = float(input("Room length (m): "))
width = float(input("Room width (m): "))
circulation = float(input("Additional circulation (%): "))

area = calculate_area(length, width)
total = calculate_total_area(length, width, circulation)

print(f"Net Room Area: {area:.2f} sqm")
print(f"Total Area: {total:.2f} sqm")
