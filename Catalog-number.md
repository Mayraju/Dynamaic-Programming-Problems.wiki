The Catalog numbers form a sequence of natural numbers that occur in various counting problems.


# Examples:

1) Count the number of expressions containing n pairs of parentheses which are correctly matched. For n = 3, possible expressions are ((())), ()(()), ()()(), (())(), (()()).

2) Count the number of possible Binary Search Trees with n keys (See this)

3) Count the number of full binary trees (A rooted binary tree is full if every vertex has either two children or no children) with n+1 leaves.

4) Given a number n, return the number of ways you can draw n chords in a circle with 2 x n points such that no 2 chords intersect.
5) The number of stacks permutation possible 
6) the number of ways intersect n pairs of parenthesis in n+1 word. example: n = 2 --> Given string abc the possible parenthesis is (a(bc)),((ab)c).


The first few catalogs numbers are  1, 1, 2, 5, 14, 42, 132, 429, 1430, 4862, …

if we observe the series we find   c1 = c0 * c0 --> c1 = 1 * 1 = 1.
                                   c2 = c0*c1 + c1 * c0 --> c2 = 1+1 = 2
                                   c3 = c0 * c2 + c1 * c1 + c2 * c0  --> 1*2 + 1*1 + 2*1 = 5

the series follows like this.

          c(n+1) = summation(i=0 to n)(c(i)*c(n-i);   for n>=0;
    we can generalize this to put n = n-1;
        c(n) = summation(i=0 to n-1)(c(i)*c(n-1-i) --> for n>=1
  

            we can equate this to like this --> c(n) = 2n(c)n* 1/n+1 

