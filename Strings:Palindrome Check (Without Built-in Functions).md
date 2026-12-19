# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program

s = "google"

rev = s[::-1]

if s == rev:
    
    print("Palindrome")
else:
    
    print("Not a Palindrome")

## Output
Not a Palindrome

<img width="262" height="155" alt="Screenshot 2026-12-19 194726" src="https://github.com/user-attachments/assets/8e67c112-dbef-410f-9821-0713908fc647" />

## Result
Thus, the Python program to check whether the string "google" is a palindrome using string slicing was executed successfully.
