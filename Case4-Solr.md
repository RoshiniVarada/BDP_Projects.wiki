# PROJECT BASED EXAM -- SOLR USE CASE

***

## TEAM MEMBERS AND CONTRIBUTION

* _Roshini varada --Facebook Mutual Friends_

   Project link -- https://github.com/RoshiniVarada/BDP_Projects/tree/master/Case1-FacebookMutualFriends

   Wiki link -- https://github.com/RoshiniVarada/BDP_Projects/wiki/Case1-FacebookMutualFriends

* _Zakari, Abdulmuhaymin --Youtube analysis_

   Project link -- https://github.com/RoshiniVarada/BDP_Projects/tree/master/Case2-YouTubeAnalysis

   Wiki link -- https://github.com/RoshiniVarada/BDP_Projects/wiki/Case2-YouTubeAnalysis

* _Sarika Reddy Kota -- Hive Use case_

   Project link -- https://github.com/RoshiniVarada/BDP_Projects/tree/master/Case3_HiveUseCase

   Wiki link -- https://github.com/RoshiniVarada/BDP_Projects/wiki/Case3_Hive_Usecase

* _Pallavi Arikatla -- Solr use case_

   Project link -- https://github.com/RoshiniVarada/BDP_Projects/wiki/Case4-Solr

   Wiki link -- https://github.com/RoshiniVarada/BDP_Projects/wiki/Case4-Solr

***

## OBJECTIVE : 
   Implementation of queries in Apache Solr using Apache lucene.

## INTRODUCTION: 
   * Solr is a search platform that is built using Lucene which is truly compatible and highly scalable. 
   * Solr indexes and stores the documents.
   * As soon as we search for a particular keyword, it hits the solr and returns every possible relatable results searching from several other websites.

***

## IMPLEMENTATION:

   *  Open a new terminal in cloudera.
   
   * Create schema configuration for the selected dataset.
     
     solrctl instancedir --generate /tmp/hero4

     gedit /tmp/hero4/conf/schema.xml

   * A schema page pops up which is to be edited. Replace all the id's with the id's present in the dataset and change the unique id with first id in the dataset.

   * Now we have to create this dataset in the Solr interface. Type the following commands which helps in pushing the dataset to Solr page.
    
     Create instance directory:

     solrctl instancedir --create hero4 /tmp/hero4

     solrctl collection --create hero4

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/project_based_exam/Documentation/1%20dataset1%20(create).PNG)

   * Similarly now apply this to another dataset if required. And the commands are as follows:

    Create schema configuration:

    solrctl instancedir --generate /tmp/sh

    gedit /tmp/sh/conf/schema.xml

    Create instance directory:

    solrctl instancedir --create sh /tmp/sh

    solrctl collection --create sh

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/project_based_exam/Documentation/2%20dataset2%20(create).PNG)

    * Now get to Solr interface and select the dataset created.

    * Click on documents --> Change file type (CSV) --> Copy the entire data in the dataset and place it under documents column --> Sumbit the document.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/project_based_exam/Documentation/3%20document%20upload.PNG)

    * If your document import is successful you can observe the following after submitting the document.

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/project_based_exam/Documentation/3%20import%20sucessful.PNG)

    * Now you are ready to run the queries.

### Queries:

    * Keyword matching: Searches for a particular word in the entire index and displays that data present in the entire dataset.

      Eye_color: blue

![](https://github.com/PallaviArikatla/Big-Data-Programming/blob/master/project_based_exam/Documentation/4%20q1%20keyword%20matching1.PNG)

    * 
      

     


