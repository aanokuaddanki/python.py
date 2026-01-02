# python.py
def psum(number) :
    sum_of_multiples = 0
    print(f"Multiplication table of {number}:")
    for i in range(1, 11) :
        multiple =  number * i
        print(f"{number} X  {i} = {multiple}")
        sum_of_multiples +=multiple
    print(f"Sum of multiples:  {sum_of_multiples}")


#driver code
number = int(input("Enter a number:  "))
psum(number)
        
