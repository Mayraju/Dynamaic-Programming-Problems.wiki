Welcome to the Dynamic# -Programming-Problems wiki!

# Basic Problems:


1.Ugly Numbers:

   Ugly numbers are numbers whose only prime factors are 2, 3, or 5. The sequence 1, 2, 3, 4, 5, 6, 8, 9, 10, 12, 15, … shows the first 11 ugly numbers. By convention, 1 is included.

    Before going to the problem let understand first, What is meant by Ugly numbers?
    
     # Ugly Number:  To Check The Number is Ugly, Divide The number using the Greatest divisible powers of 2,3, and 5 if the number equal to 1 then it is ugly otherwise it is not.

  ## Example: let take 24 is an Ugly Number or not.
                                       a = 24  b = 2,3, or 5.
                first, divide 24 by 2      24%2 == 0 --> yes we need to divide the number until we can't divisible. 
                                          while(a%b == 0)
                                         {
                                              a=a/b;
                                         }
                                        return a;
 
                                        step1:
                                                                    1.24%2 == 0.  24/2 = 12
                                                                    2. 12%2 == 0.  12/2 = 6
                                                                    3.  6%2 == 0.   6/2 = 3.
                                                                    4.  3%2 != 0        In this 3 not divisible by 2,now we need check that number will divide by 3 or 5 
                                   step2:    1. 3%3 == 0    3/3 = 1;
                                             2. 1%3 != 0     return a.

                                   step3:   1.  1%5 != 0  return a;

                                     we can say that 24 is Ugly Number.
















                                          }
 
                                  


