cart = []

while True:
    print("\n1 Add Item\n2 Remove Item\n3 Update Quantity\n4 Display Bill\n5 Exit")
    ch = int(input("Enter choice: "))

    if ch == 1:
        name = input("Item name: ")
        qty = int(input("Quantity: "))
        price = float(input("Price: "))
        cart.append([name, qty, price])

    elif ch == 2:
        name = input("Enter item to remove: ")
        for i in cart:
            if i[0] == name:
                cart.remove(i)

    elif ch == 3:
        name = input("Item name: ")
        for i in cart:
            if i[0] == name:
                i[1] = int(input("New quantity: "))

    elif ch == 4:
        total = 0
        for i in cart:
            cost = i[1] * i[2]
            print(i[0], "Qty:", i[1], "Cost:", cost)
            total += cost
        print("Total Bill:", total)

    elif ch == 5:
        break
