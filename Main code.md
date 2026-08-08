import random
import string
import json
import os
from datetime import datetime

FILE = "my_passwords.json"

def generate_password():
    try:
        length = int(input("Kitne letters ka password chahiye? (8-32): "))
        if length < 8: length = 8
    except:
        length = 12

    chars = string.ascii_letters + string.digits + "!@#$%^&*"
    password = ''.join(random.choice(chars) for _ in range(length))
    print(f"\n✅ Tera Strong Password: {password}\n")

    save = input("Save karna hai? (y/n): ").lower()
    if save == 'y':
        site = input("Kis liye? (ex: Instagram): ")
        save_password(site, password)
    return password

def check_strength(pwd):
    score = 0
    if len(pwd) >= 8: score+=1
    if any(c.isupper() for c in pwd): score+=1
    if any(c.islower() for c in pwd): score+=1
    if any(c.isdigit() for c in pwd): score+=1
    if any(c in "!@#$%^&*" for c in pwd): score+=1

    levels = ["Bahut Kamzor 😰","Kamzor 😐","Theek hai 🙂","Strong 💪","Bahut Strong 🔥"]
    print(f"Strength: {levels[score-1] if score>0 else levels[0]} ({score}/5)")

def save_password(site, pwd):
    data = {}
    if os.path.exists(FILE):
        with open(FILE, "r") as f:
            try:
                data = json.load(f)
            except:
                data = {}
    data[site] = {"password": pwd, "date": datetime.now().strftime("%d-%m-%Y")}
    with open(FILE, "w") as f:
        json.dump(data, f, indent=2)
    print(f"🔒 {site} ka password save ho gaya!\n")

def view_passwords():
    if not os.path.exists(FILE):
        print("Abhi koi password save nahi hai!\n")
        return
    with open(FILE, "r") as f:
        data = json.load(f)
    print("\n--- Tere Saved Passwords ---")
    for site, info in data.items():
        print(f"{site} : {info['password']} | {info['date']}")
    print()

# MAIN LOOP
print("🔐 Pai Gaon Secure Vault - CEO Edition")
while True:
    print("1. Strong Password Banao\n2. Password Strength Check Karo\n3. Saved Passwords Dekho\n4. Exit")
    ch = input("Bata (1-4): ")
    if ch == "1":
        generate_password()
    elif ch == "2":
        pwd = input("Password daal check karne ke liye: ")
        check_strength(pwd)
        print()
    elif ch == "3":
        view_passwords()
    elif ch == "4":
        print("Bye CEO! Passwords safe rakho!")
        break
    else:
        print("1-4 me se chun!\n")
