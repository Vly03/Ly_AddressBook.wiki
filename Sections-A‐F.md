**Section A - Description**

A1) State of System - All parts are functional including the 6 primary functions: a) Load, b) Add, c) Remove, d) Find, e) List, f) Quit. The two break points that would crash the program are loading a text file that does not exist, and removing/finding a contact that does not exist. Both break points have been addressed and patched out. For the first one with a nonexistent text file, I implemented a try catch block to handle the FileNotFoundException. For the second break point, an conditional boolean was added to verify that the contact exists before continuing.

A2) List of Classes 

Load: O(n) - While() loop to visit each line of the text file once which is linear so O(n)

Addition: O(1) - Uses no data structure, there is no loop at all and the prompt methods it calls also contain no loops.

Remove: O(n) - An array list matchedIndex to hold the indicies that match the entries that the user wants to remove. One for loop to linearly search all of entriesList so O(n).

Find: O(n) - One for loop to visit each entry of entriesList once, which is linear so O(n)

List: O(n log n) - The Java Collections.sort() method runs in O(n log n) as it uses merge sort to alphabetically sort the strings.  


**Section B: JavaDoc URL**

[https://vly03.github.io/Ly_AddressBook/](https://vly03.github.io/Ly_AddressBook/)

**Section C: UML/Design**

![](https://raw.githubusercontent.com/Vly03/Ly_AddressBook/master/umldiagram.png)

**Section D: Working Screenshots**

D1) Load

![](https://i.ibb.co/sV5SH8r/aa1.png)
![](https://i.ibb.co/4MKCTFV/aa2.png)
![](https://i.ibb.co/bXYcLtz/aa3.png)

D2) Add, List

![](https://i.ibb.co/cCpV0k9/b1.png)
![](https://i.ibb.co/ydBQK96/b2.png)
![](https://i.ibb.co/dBfCv5b/b3.png)
![](https://i.ibb.co/XLRywNz/b4.png)

D3) Remove, List

![](https://i.ibb.co/7WQfqLV/c1.png)
![](https://i.ibb.co/QffTbjD/c2.png)

![](https://i.ibb.co/1ZJMBN9/c3.png)

D4) Find one entry, Find no entries

![](https://i.ibb.co/mGM3791/d1.png)
![](https://i.ibb.co/rmwzr5H/d2.png)

**Section E: Commit Hisotry**
![](https://i.ibb.co/J2JQHRB/commit1.png)
![](https://i.ibb.co/6XTcVcf/Cmit2.png)
![](https://i.ibb.co/QjMFmHr/cmit3.png)
![](https://i.ibb.co/6NjMHcF/Cmit4.png)
![](https://i.ibb.co/BTnBv8k/Cmit5.png)
![](https://i.ibb.co/zmX8Mjn/classtree.png)

**Section F: Demonstrate Project**

[https://youtu.be/NCEIgzYGpyA](https://youtu.be/NCEIgzYGpyA)
