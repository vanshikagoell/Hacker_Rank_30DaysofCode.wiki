Day 4 (Class vs. Instance)
_Task:_
_Write a Person class with an instance variable, age, and a constructor that takes an integer, initialAge, as a parameter. The constructor must assign initialAge to age after confirming the argument passed as initialAge is not negative; if a negative argument is passed as initialAge, the constructor should set age to 0 and print Age is not valid, setting age to 0.. In addition, you must write the following instance methods:_
_yearPasses() should increase the age instance variable by 1._
_amIOld() should perform the following conditional actions:_
_If age<13, print You are young.._
_If age>13 and age<18, print You are a teenager.._
_Otherwise, print You are old.._
_To help you learn by example and complete this challenge, much of the code is provided for you, but you'll be writing everything in the future. The code that creates each instance of your Person class is in the main method. Don't worry if you don't understand it all quite yet!_
_Input Format:_
_Input is handled for you by the stub code in the editor._
_The first line contains an integer, T (the number of test cases), and the T subsequent lines each contain an integer denoting the age of a Person instance._
_Output Format:_
_Complete the method definitions provided in the editor so they meet the specifications outlined above; the code to test your work is already in the editor. If your methods are implemented correctly, each test case will print 2 or 3 lines (depending on whether or not a valid initialAge was passed to the constructor)._
