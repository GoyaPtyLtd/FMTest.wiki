A TESTSUITE has many TESTSCRIPTS  
A TESTSCRIPT has many TESTS   
A TEST has many ASSERTIONS  

At the end of my Engage 2025 talk the question was asked 'What's the difference between a Test and an Assertion'. I realised that I hadn't defined that well at all (I glossed over it in my jet lag)... And my answer doesn't make it any clearer.  

All of these (TESTSUITE, TESTSCRIPT, TEST(CASE), ASSERTION) in their own right can be refered to as a TEST. Makes sense right!   
That's because it's all about context, who you are talking to, and their undertanding.   
Also in many programming langauges you can have as many parent-child test levels as you like!  
So it's often easier to say TEST for all of them.  

Then as you're knowledge and understanding increases you start to categorise TESTSUITES into all kinds if things.    
Corrective, Complete, Partial, Selective, Progressive, Smoke/Smell/Sanity. Just to name a few. At the end of the day none of these matter in most FileMaker environments. Just start testing your code and run the tests that are to do directly with what your working on often. When your ready to put that into production. Run all the tests you have.




Lets's start with a very simple TEST. We don't even need to define the test, just the assertions.

```
  Set Variable[$greeting; GreetCustomFunction("AUS")]
  Set Variable[$assert; FMT.Assert.Equal ( "GreetCustomFunction, Australian"; $greeting ; "G'Day" )]

  Go to Layout[FMT]
  Perform Script[FMT:WriteOutputBuffers]
```

We'll see:  
Todo
