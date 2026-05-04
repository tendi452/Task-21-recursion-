# Task-21-recursion-
applied recursion 

# recursion is basiacally repitition of a base or siimplest case  
# steps to recursion :
Step 1 : finding our base case 
Step 2 : wor towards base case 

example : 
# 4! = 24 : 4*3*2*1 
# n(n - 1) our recursive case 

def factorial(n) : 
# arguement n, followed by an if statement : 

  if n == 1
     return 1 
# 1 is our simplest case 

  return n * factorial(n - 1) 
# (n - 1) is atep 2 where we work towards our ssimplest case as n - 1 will eventually get us to 1 

print(factorial(4))
# Python will return 24, recursion is complete. 
