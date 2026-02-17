# Draw-a-Circle-of-Squares-Using-Turtle-Code-
import turtle

x = turtle.Turtle()

def square(angle):
    x.forward(100)
    x.right(angle)
    x.forward(100)
    x.right(angle)
    x.forward(100)
    x.right(angle)
    x.forward(100)
    x.right(angle+10)

for i in range(36):
    square(90)

Output:
(A Turtle graphics window opens showing a circular pattern of squares)


