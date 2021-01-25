ICP-1 (22-Jan-2021)

# **Question - 1** 
State differences between Python 2 and Python 3 version.
## Answer
Main differences between Python 2 and Python 3 are :
  1. Strings are stored in ASCII by default in Python 2 where as strings are stroed in UNICODE by default in Python 3.
  2. Python 2 rounds the value to the nearest whole number where as Python 3 gives exact value. 
  3. In python 2, print function works without braces where as in python 3, print() function works only with braces,
  4. xrange() is not available in python 3 where xrange() returns iterator object. The range() function in python 3 is used to iterate a list.
  5. Python 3 is simple and understandable when compared with Python 2.

    print(type("Python"))     # prints type
    print(type(b"Python"))    # prints type of bytes stored
    
    a=7           
    b=2             
    result=a/b                # dividing a with b 
    print(result)             # gives the expected result with float value in python 3                

    print("Python")           # need braces to print in python 3                   
    
    list = [1,2,3,4,5,6,7,8]  # list of length 8              
    for i in range(1,5):      # range funtion iterates the list               
        print(i),                       
    for i in xrange(1,5):     # displays NameError: name 'xrange' is not defined in python 3                    
        print(i),                             
Output  
for i in xrange(1,5):                      
NameError: name 'xrange' is not defined                       
<class 'str'>                
<class 'bytes'>               
3.5           
Python 
1                
2               
3                     
4                        

# **Question - 2** 
Input the string “Python” as a list of characters from console, delete at least 2 characters, reverse the resultant string and print it.
## Answer      
         if __name__ == '__main__':           
         print ("enter string\n")         
         n = input()                           # to enter input in console            
         s = n[:len(n)//2] + n[len(n)//2+2:]   # len() function is used to traverse the string through half the way and skip 2 characters
         print("Output string is :\n",s[::-1]) # prints the resultant string in reverse     
            
Input-1 : Python            
Output-1 : ntyP  

Input-2 : Hello World!                   
Output-2 : !dlr olleH    

# **Question - 3**       
Write a program that accepts a sentence and replace each occurrence of ‘python’ with ‘pythons’ without using regex.                          
## Answer
            if __name__ == '__main__':
               print("Enter the string\n")
               s = input() # enter input in console
               for i in s.split():                      # split() function used to split the given string
                     if i == "Python":
                        s = s.replace(i,"Pythons")      # replacing Python with Pythons
                     elif i == "python":
                        s = s.replace(i,"pythons")      # replacing python with pythons
               print(s)

Input-1 : I love python              
Output-1 : I love pythons

Input-2 : Python is python                    
Output-2 : Pythons is pythons