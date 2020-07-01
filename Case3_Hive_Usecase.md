# **Team Members and collaboration:**

**Roshini varada         --Facebook Mutual Friends**

**Zakari, Abdulmuhaymin  --Youtube analysis**

**Sarika Reddy Kota      -- Hive Use case**

**Pallavi Arikatla       -- Solr use case**

# **Idea:**
 
  i)To Create Hive Table and perform queries for Use case based on Superheroes data set

 ii)To Use built-in functions in the queries

iii)To Perform 10 intuitive questions in Data set

# **Usage of Project:**

* Hive is a warehouse system that is used to store structured data on HDFS.

* Hive is similar to SQL and used for reading writing and managing the large datasets which are stored in Hadoop. 

* Hive uses HiveQL to implement the queries.

# **Software Required:**

Virtualbox, Cloudera, Github

# **Implementation:**

i)To enter into Hive

  Hive 

ii)Using Hive database for creating the table using below command:

  use hivedb;

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/entering_hive.PNG)

iii) we have chosen Super_heroes dataset for this Use case

iv) Create a table1 called super_heroes:

   create table heroes_info(id int, name string, gender string, eyecolor string, race string, haircolor string, height int, publisher string, skincolor string, alignment string, weight int) row format delimited fields terminated by ‘,’ stored as textfile;

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/creating_table1.PNG)

v) Load the heroes_information.csv into the newly created table super_heroes

   load data local inpath‘/home/cloudera/Downloads/heroes_information’ into table super_heroes; 

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/table1_loading.PNG)

vi) Now check the super_heroes table whether data has been loaded into table using below command: 

vii)select * from heroes_info;

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/displaying_table1.PNG)
![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/displaytable1_output.PNG)

viii)Create table2 called super_heroes_power_data using below command:

create table super_heroes_power_data(hero_names string, Agility, string, AcceleratedHealing string, LanternPowerRing string, DimensionalAwareness 
string,ColdResistance  string, Durability string, Stealth  string, EnergyAbsorption  string, Flight string) row format delimited fields terminated by 
',' stored as textfile;

ix)Load the super_hero_powers.csv into the newly created table super_heroes_power_data:

    load data local inpath‘/home/cloudera/Downloads/super_hero_powers’ into table super_heroes_power_data; 

x) Check the super_heroes_power_data table whether the data has been loaded into table using below command:

    select * from super_heroes_power_data

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/creating_loading_table2.PNG)

### **Now performing 10 queries in Hive.**

## **Query1:**

To get the total weight of all the heroes whose height is greater than 100 using builtin function sum.

Select sum(weight) from super_heroes where height>100;

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/query_1.PNG)

## **Query2:**

To get the name and height of heroes order by height.

Select name,height from super_heroes order by height desc limit 10;

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/query_2.PNG)

## **Query3:**

Concatenate the gender and height of heroes who has no hair color using builtin function concat.

Select concat(gender,"--",height) from super_heroes where haircolor="No Hair";

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/query_3.PNG)

## **Query4:**

Getting the average height of the heroes whose gender is female using builtin function avg.

Select avg(height) from super_heroes where gender="Female";

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/query_4.PNG)

## **Query5:**

To Print name of the heroes whose height is between 150 and 160.

Select name from super_heroes where height between 150 and 160;

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/query_5.PNG)

## **Query6:**

To print the Gender of the Heroes.

Select gender, case when gender = 'Male' then 'male_gender' else 'female_gender' end from super_heroes;

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/query_6.PNG)

## **Query7:**

writing a join query to join two tables super_heroes and super_heroes_power_data and print the selected columns from two tables.

Select a.name,a.haircolor,b.energy_absorption from super_heroes a join super_heroes_power_data b on a.name=b.hero_name where b.energy_absorption == "TRUE";

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/query_7.PNG)

**Query8:**

create a table called table_joined and store the selected columns from both the tables into newly created table.

Create table table_joined (hero_name string, eyecolor string, agility string, durabililty string)
row format delimited
fields terminated by ','
stored as textfile;

Insert into table table_joined select a.name,a,eyecolor,b.agility,b.durability from heroes_info a join super_heroes_power_data b on a.name=b.hero_name;
Select *from joined_table;

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/query_8.PNG)

## **Query9:**

Get count of heroes whose height is between 170 and 200, weight is between 50 and 100.

Select count(id) from super_heroes where (height between 170 and 200) and (weight between 50 and 100);

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/query_9.PNG)

## **Query10:**

Get name of the heroes in which publisher includes 'Comics'.

select name from super_heroes where publisher like '%comics%';

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case3_HiveUseCase/screenshots/query_10.PNG)

## **Challenges:**

 As Hive does not support subqueries in a SELECT statement, it was difficult for me while writing queries using 2 tables columns

## **Integration:**

We could successfully complete this project, which has four use cases. As there are 4 Use cases we have chosen based our choice and worked accordingly so, it was not difficult as we have worked independently.  

## **Links of other Cases:**

Use-case1 -FacebookMutualFriends:

Project-link -https://github.com/RoshiniVarada/BDP_Projects/tree/master/Case1-FacebookMutualFriends

Wiki-link-https://github.com/RoshiniVarada/BDP_Projects/wiki/Case1-FacebookMutualFriends

Use-case2-YouTubeAnalysis:

Project-link-https://github.com/RoshiniVarada/BDP_Projects/tree/master/Case2-YouTubeAnalysis

Wiki-link-https://github.com/RoshiniVarada/BDP_Projects/wiki/Case2-YouTubeAnalysis

Use-case4- Solr_Usecase:

Project-link- https://github.com/RoshiniVarada/BDP_Projects/tree/master/Case4_Solr%20usecase

Wiki-link- https://github.com/RoshiniVarada/BDP_Projects/wiki/Case4-Solr




