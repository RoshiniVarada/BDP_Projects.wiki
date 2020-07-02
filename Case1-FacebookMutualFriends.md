
#  Team Members and collaboration:


Roshini varada --Facebook Mutual Friends

Zakari, Abdulmuhaymin --Youtube analysis

Sarika Reddy Kota -- Hive Use case

Pallavi Arikatla -- Solr use case


# Idea:

To identify the Mutual Friends of two people in a network with the help of map-reduce. The Map reduce algorithm has two functions map() and reduce() functions where the mapper takes key as the person and value as his list of friends. The mapper emits the outputs with sets of key value pairs where pair of users becomes the key and the combined list of sets of their friends becomes the value. This will be given as an input to the reducer which will perform intersection of the both sets to identify the common friends.


# Usage or the real time scenario:

Facebook or the other social networking sites identifies the mutual friends between people.Whenever we visit somebody's profile the mutual contacts for the both profiles will be displayed.

### Example:

If A and B has C,D as their common friends,If A visits B's profile A can identify C,D as their mutual friends and vice versa.

# Approach and solution: 

## Flow Chart or Pictorial Representation:

1.The identification of mutual friends for a unit takes place in 5 phases.They are

a.Input

b.Split

c.Map

d.Shuffle

e.Reduce

The below diagram represents how the input transforms in each phase.

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/1.PNG)


## Algorithm:

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/3.PNG)


## Implementation

1.Create a new project and add necessary jar files.


![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/9.PNG)


2.Create a folder structure in the eclipse with input and output folders.

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/10.PNG)


###  Input 

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/2.PNG)

The input indicates 5 people A,B,C,D,E with their respective friends.Each are seperated by tab spaces.


## Program


### MainMethod:

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/4.PNG)

### Mappercode

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/5.PNG)

### Reducercode

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/6.PNG)

## Creating Configuration in eclipse

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/7.PNG)

## Setting arguments input and output

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/8.PNG)

3.Run the program and the output at mapper is generated as follows.

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/11.PNG)


4.The final output is generated as follows.

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/10.PNG)


# Steps to view the output in HUE Browser

5.Now export the project in to jar file in the eclipse

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/12.PNG)


6.Now load the input data into the hdfs using the command

"hadoop fs -put facebookinput.txt  project1/input"


7.The input in hue broswer looks as follows.

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/14.PNG)


8.Now run the jar file that is generated in the eclipse using the following command.

"hadoop jar FacebookFriends.jar FaceBookMutualFriends project1/input  project1/output"


9.Then the output can be viewed in the hue browser as follows.


![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/15.PNG)



# Challenges faced

1.The coding part was almost fine but faced the json mapping error because there was no default constructor in the program which was later solved by downloading and adding two external jar files to the project.

**Error:**

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/16.PNG)


**Added Jar files to resolve the error:**

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case1-FacebookMutualFriends/Screenshots/17.PNG)

### Integration and Milestones

Luckily there are no issues with the group in splitting the work and since all the cases are independent from each other there are no difficulties faced in this point.

# Links

## Link for YouTube Video

https://youtu.be/KmpgsL1s_So


## Team Members Links

Use-case1 -FacebookMutualFriends

Project-link -https://github.com/RoshiniVarada/BDP_Projects/tree/master/Case1-FacebookMutualFriends

Wiki-link-https://github.com/RoshiniVarada/BDP_Projects/wiki/Case1-FacebookMutualFriends

Use-case2-YouTubeAnalysis

Project-link-https://github.com/RoshiniVarada/BDP_Projects/tree/master/Case2-YouTubeAnalysis

Wiki-link-https://github.com/RoshiniVarada/BDP_Projects/wiki/Case2-YouTubeAnalysis

Use-case3- Hive_UseCase

Project-link- https://github.com/RoshiniVarada/BDP_Projects/tree/master/Case3_HiveUseCase

Wiki-link- https://github.com/RoshiniVarada/BDP_Projects/wiki/Case3_Hive_Usecase

Use-case4- Solr_Usecase

Project-link- https://github.com/RoshiniVarada/BDP_Projects/tree/master/Case4_Solr%20usecase

Wiki-link- https://github.com/RoshiniVarada/BDP_Projects/wiki/Case4-Solr









