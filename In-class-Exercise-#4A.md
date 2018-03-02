CS5542 Big Data Apps and Analytics 
 In-class Exercise #4A
 
TensorFlow Programming:  
 
Write a Tensor Flow program for the following Task.  
Implement Linear Regression for the given data 

trX=np.linespace(0,10,100)
trY=4*trX+6

and report its 

a.	Training cost
b.	Testing cost 
c.	Absolute Mean Square Loss Difference. 

1. Setting Project Interpreter.
We need to change the Project Interpreter to python.exe of Anaconda3. Beside, we need add ternsorflow and numpy.
![](https://github.com/maxumkc/ICP6/blob/master/Interpreter.png?raw=true)
2.We change the data and adding radom 100 data
![](https://github.com/maxumkc/ICP6/blob/master/Code.png?raw=true)

3.We get the result.
Optimization Finished!
Optimization Finished!
Training cost= 1.0586816e-06 W= 4.0002437 b= 5.9973955 

Testing... (Mean square loss Comparison)
Testing cost= 2.3327122
Absolute mean square loss difference: 2.3327112

Process finished with exit code 0

