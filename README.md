print("WELCOME TO THE BILL GENERATOR")
Name = input("name :----- ")
date = input("Date :----- ")
food = []
price = []
total = 0

while True:
food = input("enter a food (q to quit)")
if food.lower() = ("q"):
     break
else:
price = float(input("enter cost of {food}: $))
        prices.append(price)
        foods.append(food)
print("")
print("----- YOUR CART -----")

for food in foods:
print(foods,"")

for price in prices:
total+=price
print("")
print("your total is {total} : $ ")