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

D1) 
![](https://media.discordapp.net/attachments/1211980661154512926/1211980684542091284/a1.png?ex=65f02bf8&is=65ddb6f8&hm=995bf8d6dfa2890f4012cc51568a78e575863931c677ec8651d8d12bac41b8d9&=&format=webp&quality=lossless&width=1920&height=813)
![](https://media.discordapp.net/attachments/1211980661154512926/1211980701285621810/a2.png?ex=65f02bfc&is=65ddb6fc&hm=00c068a17314bdd6aefcec4efd89f56901e8731bfaf4f4139cd06dbb54e4ceae&=&format=webp&quality=lossless&width=1080&height=898)
![](https://media.discordapp.net/attachments/1211980661154512926/1211980717232492584/a3.png?ex=65f02c00&is=65ddb700&hm=e644b92fbcc60cdd3b8f077bf8ce0a450b286351493bcb8569900b2e792fd387&=&format=webp&quality=lossless&width=1148&height=898)

**Section E: Commit Hisotry**

**Section F: Demonstrate Project**
