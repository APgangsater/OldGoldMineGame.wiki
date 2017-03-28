                                              Java Question




1.Why is Java called the “Platform Independent Programming Language”?

Ans. After java is executed , it can run on any platform without executed again.



2.What is the difference between JDK and JRE?


Ans. JRE is for execution , but JDK is for execution , compilation and development.



3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”?


Ans.	There are byte , short , int , long , float  , double , boolean ,and char. Autoboxing is  the primitive data’s conversion by Java compiler between their consistent object wrapper classes .  If the conversion goes different ways, it calls unboxing.


 For example


ArrayList<Integer>numList = new ArrayList<Integer>();


int num = 5;

numList.add(num);     // autoboxing (int --> Integer)

int value = numList.get(0);     // unboxing (Integer --> int)





	4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?


Ans.	Method can be called without creating an instance of class , and for resulting the objects(System.out.print()).





		5. Why can’t you access “non-static variables” in the “static” context?


Ans. 	Non-static variables are instance variables which are available only their's class  and other class cannot use them, but static context is created when the class is loaded for the first time and not during instance creation and other class can use it.

		6. What is a constructor? What does a “default constructor” look like?


Ans. 	Constructor is a method that we use to set  the variable of that class. 
In default constructor, there are no implement variable in there.




		7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?


Ans.	s1 != s2 because it was declare in different instance.



		8. What is the difference between the “==” operator and the “equals” method?


Ans.	 = = operator is used to compares two object references and checks are they in the same case. Equals is a method for String this is used to compare two string and checks are they equal.



		9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?


Ans.	String is unchangeable , but StringBuilder and StringBuffer are changeable. StringBuilder is better than StringBuffer when run in single thread.


		10. What is the difference between the “final” keyword and the “finally” keyword?


Ans.	Finally is used to put in important code.  it will be executed whenever exception is handled or not.
 Final is used for class , method , and variable. For class, it can’t be inherited , method can’t be overridden , variable can’t be change.


	11.  What are Java’s “enum” classes?



Ans.	The classes those contain the possible data such as gender , color ,  grade , etc. for example 



public class Enum {

    public static void main(String args[]){

        Grade grade = Grade.A;

        int score = 0;

        switch( grade ) {

            case A : score = 4; break;

            case B : score = 3; break;  

            case C : score = 2; break;

            case D : score = 1; break;

        }
 

        System.out.println( "Grade " + grade + " : Score = " + score );     
 
    }

}
 
enum Grade {

    A, B, C, D

}





		12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?




Ans.	        -	 java.util.Set
		-	 java.util.SortedSet
		-	 java.util.NavigableSet
		-	 java.util.Queue
		-	 java.util.concurrent.BlockingQueue
		-	 java.util.concurrent.TransferQueue
		-	 java.util.Deque
		-	 java.util.concurrent.BlockingDeque




