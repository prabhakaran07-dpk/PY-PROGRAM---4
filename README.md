# PYTHON MODULE---4

### NAME : DEEPAK PRABHAKARAANN VB
### REFERENCE NUMBER : 212225060045
### DATE : 01.06.2026

# EXPERIMENT-4(A): DICTIONARY

## AIM
Write a program in Python that asks the user to enter ten integers of their choice and return them a dictionary
whose keys are the entered integers and whose values are 'prime' or 'not prime' depending on the entered integer.

## ALGORITHM
* **Start**
* **Define Prime Check Function**: Create a helper function that takes an integer as input, determines if it is prime (greater than 1 and has no divisors other than 1 and itself), and returns True if prime or False otherwise.
* **Initialize Dictionary**: Create an empty dictionary to store the results where keys will be integers and values will be 'prime' or 'not prime'.
* **Loop for Inputs**: Execute a loop that r(uns exactly 10 times to collect the user's choices.
* **Read Input**: Prompt the user to enter an integer during each iteration of the loop and convert the input string to an integer.
* **Evaluate and Assign**: Call the prime check function with the entered integer. If it returns True, assign the value 'prime' to that integer key in the dictionary; otherwise, assign 'not prime'.
* **Print Result**: Display the final populated dictionary to the user.
* **End**

## PROGRAM
```
keys=[]
for i in range(1,11):
    a=int(input())
    keys.append(a)
dict={}
for i in keys:
    if i<2:
        dict[i]='not prime'
    else:
        dict[i]='prime'
        for j in range(2, i//2+1):
            if(i%j==0):
                dict[i]='not prime'
                break
print(dict)
```

## OUTPUT
<img width="1155" height="475" alt="image" src="https://github.com/user-attachments/assets/76e54578-8dff-4e60-a5a7-2882c0951cdd" />

## RESULT
Thus the python program for the given question has been done successfully.


# EXPERIMENT-4(B): EXCEPTION

## AIM
Write a python program to raise an user defined exception for the guessing number problem where the user has to guess the number 10.

This program will ask the user to enter a number until they guess a stored number correctly. To help them figure it out, a hint is provided whether their guess is greater than or less than the stored number.

## ALGORITHM
* **Start**
* **Define Custom Exceptions**: Create user-defined exception classes inheriting from the base `Exception` class, such as `ValueTooSmallError` and `ValueTooLargeError`.
* **Set Target Value**: Store the target number 10 in a constant variable.
* **Start Infinite Loop**: Open a `while True` loop to continuously prompt the user until the correct number is guessed.
* **Open Exception Handling Block**: Establish a `try` block to run the input and validation logic.
* **Read Input**: Prompt the user to input their guess and convert it into an integer.
* **Evaluate and Raise Exceptions**: 
    * If the guess is less than 10, raise the `ValueTooSmallError`.
    * If the guess is greater than 10, raise the `ValueTooLargeError`.
    * If the guess is exactly 10, break out of the infinite loop.
* **Handle Exceptions**: Implement `except` blocks for the custom errors to catch them, print the corresponding hint ("Value is too small" or "Value is too large"), and allow the loop to repeat.
* **Print Success**: Display a success message indicating the user guessed the correct number.
* **End**

## PROGRAM
```
n=10
class small(Exception):
    pass
    
class big(Exception): 
    pass
try:
    a=int(input())
    if a<n:
        raise small
    elif a>n:
        raise big
    
except small:
    print("This value is too small, try again!")
except big:
    print("This value is too large, try again!")
else:
    print("Congratulations! You guessed it correctly.")
```

## OUTPUT
<img width="967" height="314" alt="image" src="https://github.com/user-attachments/assets/d2f5c0ca-15b0-46fe-b0d6-f9cedd0597b5" />

## RESULT
Thus the python program for the given question has been done successfully.


# EXPERIMENT-4(C): FILES MODULES

## AIM
<img width="984" height="475" alt="image" src="https://github.com/user-attachments/assets/86f3ec42-681a-4e0b-a619-2a30aaef66a7" />

## ALGORITHM
* **Start**
* **Define File Reading Function**: Create a helper function `read_file` that opens a given file path in read mode, reads its entire text content, and returns it.
* **Define File Creation Function**: Create a helper function `create_file` that opens a given file path in write mode and writes the provided text content into it.
* **Define Content Reversal Function**: Create the main function `reverse_file_content` that takes an input file path and an output file path as arguments.
* **Read Original Content**: Inside the reversal function, call `read_file` to retrieve the text content from the input file.
* **Reverse String Content**: Reverse the retrieved string content using Python's slicing technique `[::-1]`.
* **Save Reversed Content**: Call `create_file` to write the newly reversed string into the designated output file path.
* **Execute Script**: Define the main variables for file paths, take the input string from the user, create the source file, invoke the reversal function, and print the contents of the output file to match the test cases.
* **End**

## PROGRAM
```
def create_file(input_file_path,file_content):
    with open(input_file_path,"w") as f:
        f.write(file_content)
def read_file(output_file_path):
    with open(output_file_path,"r") as f:
        return f.read()
def reverse_file_content(input_file_path,output_file_path):
    with open(input_file_path,"r") as f:
        d=f.read()
        rec=d[::-1]
        with open(output_file_path,"w") as f:
            f.write(rec)
```

## OUTPUT
<img width="1138" height="524" alt="image" src="https://github.com/user-attachments/assets/6c2fd1b4-b12b-474e-9d56-1bf558f87fa6" />

## RESULT
Thus the python program for the given question has been executed successfully.


## EXPERIMENT-4(D): CLASSES AND OBJECTS

## AIM
write a python program to perform multiplication and floor division operation using class and if,elif..note:

class name should be CSE, function name should be setvalues( to set the values of a and b) , mul and div

case : choice 1 ->perform multiplication ,choice 2-> perform division ,  choice 0 -> exiting, other choices -> print 'invalid choice'

## ALGORITHM
* **Start**
* **Define Class**: Create a class named `CSE`.
* **Define Value Setter**: Inside the `CSE` class, define a method named `setvalues` that accepts two parameters and assigns them to the instance attributes `a` and `b`.
* **Define Multiplication Method**: Inside the class, define a method named `mul` that calculates and returns the product of `a` and `b`.
* **Define Division Method**: Inside the class, define a method named `div` that checks if `b` is not zero, then calculates and returns the floor division (`//`) of `a` by `b`.
* **Instantiate Object**: Create an instance object of the `CSE` class.
* **Start Menu Loop**: Initialize an infinite loop (`while True`) to repeatedly prompt the user for choices.
* **Read User Choice**: Prompt the user to choose an operation (1 for multiplication, 2 for floor division, 0 to exit, or any other value for invalid choice).
* **Handle Choice 0 (Exit)**: If the choice is 0, print an exiting message and break out of the loop to terminate the program.
* **Handle Valid Operations (Choice 1 and 2)**: 
    * If the choice is 1 or 2, prompt the user to input two numerical values.
    * Call the `setvalues` method on the object to initialize the attributes with the input values.
    * If choice is 1, call the `mul` method and display the result.
    * If choice is 2, call the `div` method and display the result.
* **Handle Invalid Choices**: Use an `else` block to print 'invalid choice' if the input does not match 0, 1, or 2.
* **End**

## PROGRAM
```
class cse:
    def setvalues(self,a,b,c):
        if(c==1):
            print("Result: ",a*b)
        elif(c==2):
            print("Result: ",a//b)
        elif(c==0):
            print("Exiting!")
        else:
            print("invalid choice")
a=int(input())
b=int(input())
while True:
    c=int(input())
    m=cse()
    m.setvalues(a,b,c)
    if(c==0):
        break
```

## OUTPUT
<img width="409" height="415" alt="image" src="https://github.com/user-attachments/assets/712008f5-9e48-4732-8481-d9f4db2b6ae2" />

## RESULT
Thus the python program for the given question has been executed successfully.


# EXPERIMENT-4(E): FILES MODULES

## AIM
<img width="1160" height="411" alt="image" src="https://github.com/user-attachments/assets/316ce560-a638-4d28-b35f-817967f0d943" />

## ALGORITHM
* **Start**
* **Define File Reading Function**: Create a helper function `create_file` to write initial test contents into a file path.
* **Define Line Filtering Function**: Create a function named `print_lines_with_substring` that takes `file_path` and `substring` as parameters.
* **Open File safely**: Use the `with open()` statement to open the specified file path in read mode (`'r'`) to ensure proper closure.
* **Iterate Through Lines**: Loop through the file line by line using a standard loop sequence.
* **Check for Substring**: Evaluate if the target `substring` is present inside the current line using the `in` membership operator.
* **Print Matching Lines**: If the condition is true, print the line to the console (strip trailing newlines if necessary).
* **Execute Test Logic**: Define `file_path`, read the file contents and target substring from the user inputs, invoke the helper function to create the file, and execute the main `print_lines_with_substring` function.
* **End**

## PROGRAM
```
# Function to create a file with specified content
def create_file(file_path, content):
    with open(file_path, 'w') as file:
        file.write(content)

# Function to print lines that contain a specific substring
def print_lines_with_substring(file_path, substring):
    with open(file_path,"r") as f:
        for i in f:
            if substring in i:
                print(i.strip())
```

## OUTPUT
<img width="1157" height="514" alt="image" src="https://github.com/user-attachments/assets/0f1c0cd2-e8b5-43ee-b5b7-e428e8b9e479" />

## RESULT
Thus the python program for the given question has been done successfully.

  

