# -to-find-the-most-frequent-words-from-a-file.
def add(x, y):
    print(x + y)


def subtract(x, y):
    print(x - y)


def multiply(x, y):
    print(x * y)
if y == 0:
        print("Error: Division by zero is not allowed!")
    else:
        print(x / y)


print("Enter two numbers")
n1 = input()
n2 = input()


print("Enter the operation +, -, *, /") 
op = input()


if op == '+':
    add(int(n1), int(n2))
elif op == '-':
    subtract(int(n1), int(n2))
elif op == '*':
    multiply(int(n1), int(n2))
elif op == '/':
    divide(int(n1), int(n2))
else:
    print("Invalid entry")
Output


Enter two numbers
34
45
Enter the operation +, -, *, /
*
1530


def divide(x, y):
