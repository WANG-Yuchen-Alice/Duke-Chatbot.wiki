### building jar file
[file - project structure - artifacts - '+' - jar - existing... + ***]
***: modify the path: src/main/resources //change the "java" to "resources

### line to Task "isDone" converted wrongly
words[i].trim() == "1"; //wrong
words[i].trim().equals("1"); //correct 

### line to Task "name" converted as 0
when split the read line, wanted to divided by " | "
* | should be typed as \\|