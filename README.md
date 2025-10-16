# Fundamental-Programming-Tasks
Python programming - Task 2: Fundamental Programming — includes Sum of Digits, Leap Year Checker and Reverse a Word.
#Sum of digits
num = int(input("Enter an integer: "))
total = 0
temp = num
while temp > 0:
    digit = temp % 10
    total += digit
    temp //= 10
print("The sum of digits of", num, "is:", total)

#Leap year checker
year = int(input("Enter a year: "))

if (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0):
    print(year, "is a leap year.")
else:
    print(year, "is not a leap year.")

#Reverse a word
word = input("Enter a word: ")
reversed_word = ""
index = len(word) - 1
while index >= 0:
    reversed_word += word[index]
    index -= 1
print("Reversed word:", reversed_word)
