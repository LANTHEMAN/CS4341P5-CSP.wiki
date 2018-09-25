Read in information
* Recognize line breaks/different inputs to determine the actions of the program
* Sanitize inputs in case of unexpected input information
* Store information in a meaningful way to the program

Manipulate information
* Use constraints as pruning rules or similar to choose trees to ignore
* Create a lot of possible options and do a beam search on only the promising/possible options

Output
* Output the data in the correct format as specified in the doc

Item Class
* Name (Upper case letter)
* Weight 

Bag class
* Name (lower case letter)
* Capacity (How much weight it can hold)
* Load (% filled), needs to be between 90-100%
* Contains (list of items in the bag)
* Function to put items in the bag
* Function to remove items from the bag

Unary Constraints function
* Inclusive
* Exclusive

Binary Constraints function
* Equality
* Inequality
* Mutual inclusivity

The internal representation of the problem should have a class to represent constraints as objects. ---> Making a bag class
The problem solving strategy should be an implementation of the CSP strategies and methods discussed in class and in the textbook, like an effective search method. The minimum requirement is that it should implement CSP backtracking search.

Sound heuristic(s) to select the order in which the variables are expanded:  
* Minimum remaining values (MVR) heuristic
* Breaking ties with the degree heuristic

Sound heuristic(s) to select the order in which the values are considered:  
* Least-constraining-value heuristic
* Forward Checking
* Arc Consistency Checking (use the AC-3 or the AC-4 algorithms)
* Min Conflict (this is totally different)

