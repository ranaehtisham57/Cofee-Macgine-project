milk=500 #ml
water=500 #ml
cofee_beans=200 #g
money=0.0
class Menu_item:
    items=["Espresso","Latte","Cappuccino"]
    ingredients={
    #Espresso Data
    "Espresso_milk":0,
    "Espresso_water":50,
    "Espresso_cofee":18,
    "Espresso_price":5.0,
    #Latte Data
    "Latte_milk":250,
    "Latte_water":200,
    "Latte_cofee":24,
    "Latte_price":10.0,
    #Cappuccino Data
    "Cappuccino_milk":100,
    "Cappuccino_water":250,
    "Cappuccino_cofee":24,
    "Cappuccino_price":15.0}
class Menu:
    @staticmethod
    def get_items():
        item=Menu_item()
        print('/'.join(item.items))
    def find_drink(self,drink_name):
        drink=Menu_item()
        is_find=False
        for floavour in drink.items:
            if floavour.lower()==drink_name.lower():
                print("Information of Drink...")
                name=floavour
                milk=drink.ingredients[f"{name}_milk"]
                water=drink.ingredients[f"{name}_water"]
                cofee=drink.ingredients[f"{name}_cofee"]
                price=drink.ingredients[f"{name}_price"]
                
                print(f"Name  : {name}")
                print(f"Milk  : {milk}ml")
                print(f"Water : {water}ml")
                print(f"cofee : {cofee}g")
                print(f"price : {price}$")
                is_find=True
                return True
        if is_find==False: 
            return None
class cofee_maker:
    @staticmethod
    def report():
        print(f"Milk : {milk}ml")
        print(f"Water : {water}ml")
        print(f"cofee : {cofee_beans}g")
        print(f"Balance : {money}$")
    def chk_resourse(self,drink_name):
        global milk
        global water
        global money
        global cofee_beans
        drink=Menu_item()
        name_of=None
        for flavour in Menu_item.items:
            if flavour.lower()==drink_name.lower():
                name_of=flavour
                break
        if milk<drink.ingredients[f"{name_of}_milk"]:
                return False
        elif water<drink.ingredients[f"{name_of}_water"]:
               return False
        elif cofee_beans<drink.ingredients[f"{name_of}_cofee"]:
                return False
        else:
            return True
    def make_cofee(self,drink_name):
        global milk
        global water
        global money
        global cofee_beans
        drink=Menu_item()
        name_of=None
        for flavour in Menu_item.items:
            if flavour.lower()==drink_name.lower():
                name_of=flavour
        milk-=drink.ingredients[f"{name_of}_milk"]
        water-=drink.ingredients[f"{name_of}_water"]
        cofee_beans-=drink.ingredients[f"{name_of}_cofee"]
        money+=drink.ingredients[f"{name_of}_price"]
    def make_payment(self,payment,drink_name):
        drink=Menu_item()
        name_of=None
        for flavour in Menu_item.items:
            if flavour.lower()==drink_name.lower():
                name_of=flavour
        if payment>drink.ingredients[f"{name_of}_price"]:
            payment-=drink.ingredients[f"{name_of}_price"]
            return payment
        elif payment==drink.ingredients[f"{name_of}_price"]:
            return True
        else:
            return False

menu=Menu()
menu_item=Menu_item()
cofee=cofee_maker()
print("Report of Resourses\n")
cofee.report()   
machine_system=True   
while machine_system:
    print("Here is the list of options select one of them😋")
    menu.get_items()
    choice=input("Enter cofee drink you want ☕\n")
    drink_find=menu.find_drink(choice) #finds drink and store in variablie
    #secret code to off machine
    if choice.lower()=="off":
        machine_system=False
        continue
    elif drink_find==None:
        print("wrong Choice!\nMake sure you have selected right option sir😊\nSelect option again sir\n")
    elif choice.lower() == "report":
        cofee.report()
        continue
    else:
        #print(drink_find)
        # check for resourses and store result in variable
        check_resourse=cofee.chk_resourse(choice)
        if check_resourse==True:
            payment=float(input("Enter payment for cofee\n"))
            check_payment=cofee.make_payment(payment,choice)
            if check_payment==False:
                print("Insufficient Payment")
            elif check_payment==True:
                print("Payment confirmed 💵")
                cofee.make_cofee(choice)
                print("Here is your cofee ☕. Enjoy!")
                print("Updated Resourses!\n")
                cofee.report()
            else:
                print(f"Here is payment in exchang = {check_payment}")
                cofee.make_cofee(choice)
                print("Here is your cofee ☕. Enjoy!")
                print("Updated Resourses!\n")
                cofee.report()
        else:
            print("Insufficient Resourses! Sorry😔")

