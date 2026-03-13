import os 

balance = 5000000

while True:
    print("\n--- ATM ---")
    print("1. check balance ")
    print("2. deposit money ")
    print("3. withdraw money ")
    print("4. exit ")

    option = input ("select an option")

    if option == "1":
        print(f"your current balance is: ${balance}")
    
    elif option == "2":
        deposit = float(input("enter the amount to deposit:$"))
        if deposit > 0:
            balance += deposit
            print(f"successful deposit, new balance: ${balance}")
        else: print("invalid amount.")
        
    elif option == "3":
        withdrawl = float(input("enter the amount to withdraw:$"))
        if withdrawl > 0:
            if withdrawl <= balance:
                balance -= withdrawl
                print(f"successful withdrawl, new balance:${balance}")
            else:
                print("insufficient funds.")
        else:
            print("invalid amount")

    elif option == "4":
        print("thank you for using the ATM")

        
