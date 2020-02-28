### building jar file
[file - project structure - artifacts - '+' - jar - existing... + ***]
***: modify the path: src/main/resources //change the "java" to "resources

### line to Task "isDone" converted wrongly
words[i].trim() == "1"; //wrong
words[i].trim().equals("1"); //correct 

### line to Task "name" converted as 0
when split the read line, wanted to divided by " | "
* | should be typed as \\|

### print out the special characters
look up at this website:
https://www.w3.org/TR/MathML2/isopub.html

### GUI scale the content
DialogBox.fxml -> Hbox -> layout -> 
Min Width: USE-COMPUTED_SIZE
Min Height: USE_PREF_SIZE
Pref Width: 400
Pref Height: USE_COMPUTED_SIZE
Max Width: USE_PREF_SIZE
Max Height: MAX_VALUE

### Gradle checkstyle
`gradlew checkstyleMain checkstyleTest`

### Gradle build jar file
`gradlew shadowJar`
`java -jar {jarName}`