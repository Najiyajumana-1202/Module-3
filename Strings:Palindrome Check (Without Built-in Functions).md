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
```
text = "google"
rev = text[::-1]

if text == rev:
    print(text, "is a palindrome.")
else:
    print(text, "is not a palindrome.")


```
## Output
<img width="1295" height="220" alt="image" src="https://github.com/user-attachments/assets/33d311ff-b6cb-4944-b0f0-58e8a1001291" />

## Result
Thus, the Python program to check whether the string "google" is a palindrome using string slicing was successfully executed, and the output was verified.


