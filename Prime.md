# Prime

This program is an implementation of Eratosthenes' sieve to check a number's primality. For an overview of the algorithm go to https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes.

Functions implemented in the program:

1. BinSearch
2. Generate
3. Show
4. Mark
5. nonZeroCount
6. Prime

**BinSearch:-**

This function checks whether the input number is present in the _"sieved"_ list. It is used as a check condition in Prime to stop or continue the primality check; if the number is not found in the sieved list, then the number is not prime and the loop is exited, however if it exists in the list then the number is possibly prime.

**Generate:-**

This function generates a list of numbers which will be marked to "sieve" out non-primes by the Mark function. Used in the Prime function to generate a list or a sieved list. This function is overloaded.

**Show:-**

This function is used to show the contents of the specified list. The starting index of the list has to be specified. Optional function. Used to see how the function is working; can be removed.

**Mark:-**

This function marks the multiples of the number passed to it in the current iteration as 0. Used in the Prime function.

**nonZeroCount:-**

This function returns the count of the number of non-zero elements in the generated list which is used to generate a sieved list.

**Prime:-**

The prime function called in main. The number whose primality is to be checked is is passed to the function as parameter. It first generates a list of size (N + 1) using the Generate function and sets a variable prime as 2 initially. 

It then marks the multiples of prime in the generated list as 0 using Mark; the list can then be shown using Show. 

The sieved list is generated from the original list using the overloaded Generate function which includes all unmarked numbers in the list by using the nonZeroCount function to set the size of the sieved list. 

Then BinSearch is used to check if the number exists in the sieved list. If the number exists in the sieved list the prime variable is set the to the next unmarked number in the list. The loop repeats the marking and generating steps until the exit condition is satisfied or the prime variable does not equals the input number.

It then outputs whether the input number is prime or not.

***

### PrintPrime

The program is a derivative of the Prime program. It only prints the prime numbers between an input range. It does not test the primality of a number. 

It uses the Generate and Mark function and along with a new function **FindNextPrime** which is used to find the next prime value in the list. It returns -1 if there are only 0s after the current prime in the list; it is used as an exit  condition for the loop, which repeats the marking and and finding steps until prime is set to a positive value.

After exiting the loop, the function prints the non-zero elements in the list inside the given range.
