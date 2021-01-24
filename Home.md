Welcome to the ICP-1 !

# **Question - 1** 
State differences between Python 2 and Python 3 version.
## Response
Main differences between Python 2 and Python 3 are :
  1. Strings are stored in ASCII by default in Python 2 where as strings are stroed in UNICODE by default in Python 3.
  2. Python 2 rounds the value to the nearest whole number where as Python 3 gives exact value. 
  3. In python 2, print function works without braces where as in python 3, print() function works only with braces,
  4. Python 3 is simple and understandable when compared with Python 2.

# **Question - 2** 
Input the string “Python” as a list of characters from console, delete at least 2 characters, reverse the resultant string and print it.
## Response 
   _if __name__ == '__main__':_
    _print ("enter string\n") _
    _n = input() 
_# to enter input in console__
    _s = n[:len(n)//2] + n[len(n)//2+2:] 
# len() function is used to traverse the string through half the way and skip 2 characters_
    _print("Output string is :\n",s[::-1]) 
#prints the resultant string in reverse_

