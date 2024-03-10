---
# title: 'Master Thesis \linebreak \linebreak \linebreak \linebreak \linebreak \linebreak \linebreak \linebreak'
#  Topic: Mapping the Field of Sustainable Finance based on Twitter data\linebreak
#subtitle: "Name: Jader Brenny Santana \\linebreak Matr.-Nr:52512 \\linebreak \\linebreak
 # tbd"
#  \\linebreak First examiner: Prof. Dr. -Ing. Christoph Ihl \\linebreak Second examiner:
#date: "05.11.2023"
#output:
#  pdf_document:
#    toc: yes
 # html_document:
    #toc: yes
    #df_print: paged
#abstract: \clearpage
output: 
  word_document: 
    toc: yes
    keep_md: yes
---

\pagebreak

# Statement of Honour

I hereby confirm that my thesis entitled

**Mapping the Field of Sustainable Finance based on Twitter data**

is the result of my own work. I did not receive any help or support from commercial consultants. All sources and / or materials applied are listed and specified in th thesis.

Furthermore, I confirm that this thesis has not yet been submitted as part or another examination process neither in identical nor in similar form.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Jader Brenny Santana

Date: 30.11.2023

\pagebreak

# I. Symbols and Abbreviations

to be completed and separated into a single page

# II. List of Figures

to be completed and separated into a single page

# III. List of Tables

to be completed and separated into a single page

\pagebreak

# 1. Introduction

Within the context of social networks, sustainability, finance and Data Science, Twitter plays a distinctive role to map the field of Sustainable Finance using its generated data. Almost the majority of the major Social Network players do not enable the acquisition of its data. But the ones, like Twitter, that enable this access, the data one can retrieve per units of time is limited. And to generate a meaningful insights from the big amount of data requires a objective query to generate a manageable database, otherwise not enabling a personal computer to process due to a significant large data source.

That is why RStudio, a Data Science tool, play an important role for the different steps required to access the data from any database, including, daily spreadsheets, complex data sources, and even complex webpages (Web-scrapping). The additional possibility of access of a database is via APIs, where the access of data, although in some cases called public, is controlled by the source administrator. The data acquired by these query steps, are valuable source of information for different analysis in different points of time.

Twitter database provides for each tweet not only information about the tweet content itself, but also to whom was it addressed, if it was a reply to someone else, set of hash-tags used, an numerous other data that can help us identify, in analysis with the selected database, valuable information about the relationship of this users as a social behavior.

The aim of this thesis is to provide a methodology to visualize how important individuals interact with each other, how do they respond, or generate a response from other meaningful users. Data base of Twitter, by cleaning, filtering with the important information reducing its size and generating important additional information based on the full collected database.

## 1.1 Problem statement

In a social Network, users interact with other users based on common interests, sometime clearly identifiable since they can belong to the same general area of interest, and in many cases a hidden motives. A user can very often reply to another user that has no clear connection in the population they represent. Another user can have no direct interaction with another user, and do not originally be referenced to the same field of interest, but yet seems to be related to the same users.

The iterations with the complete dataset provided by Twitter in a query is a very large dataset, and dealing with the complete table of information is computationally inefficient. Processing these information, by excluding and creating specific meaningful data, before enabling a visual representation of these groups, is necessary to graphically representing these groups of individuals, for a subsequent insight acquisition about the reasons of frequency interaction of these users

## 1.2 Structure of the thesis

This thesis is structured as follows:

\pagebreak

# 2. Background and Relevant Concepts

## 2.1 Social Networks

Describe different social networks that plays a big role

## 2.2 Data Science in General

Describe Data Science in General, Data Acquisition, Data Wrangling and Data Visualization

## 2.3 Dataset

Describe Different sources of data such as simple spreadsheet, complex databases, web-scrapping and acquisition via API

## 2.4 Softwares for Data Science - skip part

Describe RStudio in general how can it be used for the enhancement of the data handling.

\pagebreak

# 3. Analysis of the system

## 3.1 Twitter

Analyse twitter into more detail, how the platform itself works

### 3.1.1 Twitter data aquisition

Describe the data acquisition and the generated datasets from the querys

### 3.1.2 Twitter Data Meaning

Explain what every main generated data variable means

\pagebreak

# 4 Methodologies and Implementations

Data connections derived from a large database enabling a Network Analysis, can be simplified and represented using Igraph package from R. The different efficient set of functions described on the package literature are provide in abundance with different examples online, and enable the need of focus on the data preparation, rather on the data visualization. The many clarifications available on GitHub, provide a vast and quick way to understand the code being executed in R.

The proposed method describes the Data Wrangling of the large dataset, that enables the clean-up of the code and processing in a regular personal computer. A representative sample from different data sources might contain data where leads to unnecessary computer processing, contributing for an inefficiency and, in some cases, unabling it to be process without computational limitations. In some specific cases not being able to run at all. A widely used library in R, tidyverse, provide functions to pragmatically generate low cost processing databases.

A second step from the data preparation, is normally linked with the subsequent step of data visualization. Identifying how this data need to be prepared, depends on the framework of the visualization. In this step, understanding the Visualization library requirement, enables us to generate a database just with the generation of the required information for the plotting.

The third step, the subsequent process of Data Visualization, we build effective data graphics which can support answering the different questions regarding the iterations of the different actors.

## 4.1 Data Acquisition

The dataset used in this research, is derived from a search query using an API that Twitter enables access for users with a developers account. Data can be retrieve free of charge, upon registration requests in the specific part of the platform, although the limitations imposed by the platform is identified as a blocker for the requisition of large dataset. Therefore, the use of an already existent database collected and stored by the Institute of Entrepreneurship of TUHH, has been used for the next steps of this academic research.

The dataset used has a collection of tweets based on the following search terms:

`(responsible OR social OR sustainable OR sustainability OR impact OR environmental OR green OR climate OR esg OR sdgs OR taxonomy OR eutaxonomy) (investment OR investing OR finance OR banking)) OR (responsiblefinance OR socialfinance OR sustainablefinance OR impactfinance OR environmentalfinance OR greenfinance OR climatefinance OR responsiblebanking OR socialbanking OR sustainablebanking OR impactbanking OR environmentalbanking OR greenbanking OR climatebanking OR responsibleinvesting OR socialinvesting OR sustainableinvesting OR impactinvesting OR environmentalinvesting OR greeninvesting OR climateinvesting OR responsibleinvestment OR socialinvestment OR sustainableinvestment OR impactinvestment OR environmentalinvestment OR greeninvestment OR climateinvestment`

This query has generated a database of almost 18,5 million tweets, each one with 57 attributes, among them we have *author of the tweet*, *tweet text*, *to whom this Twitter has been replied to* (in case it was a reply. All these data, although originally provided in json format by the Twitter Develloper API, was provided in .Rda format. A compressed data format native from R. This same data compressing method has been used throughout the approach of this research along the different steps, to avoid running the data preparation at every attempt of new solution or in case RStudio suddenly malfunctions.

Figure XX: Twitter data provided by Institute of Entrepreneurship TUHH

![](images/Screenshot%202023-12-04%20162315.png){width="470"}

## 4.2 Data Wrangling

This important step to enable the data clean-up and preparation, enable us to work with focus on the information that mostly is important for the exploratory analysis. This step is important to be performed before the modeling of the data visualization. All functions used belong to the Tidyverse library presented in the previous chapter.

### 4.2.1 Step 1: Cleaning of the Data Content

The set of 6 database files described in the previous section, would naturally have to be merged. But due to the size of these files, the content of them had to be previously assessed to identify the unnecessary data for our analysis to enable the data to be processed.

Figure XX: All 52 attributes provided in the database for each tweet

![](images/Screenshot%202023-12-05%20145916.png){width="426"}

With the analysis of the data, the information we are looking for is not present on the 37 eliminated fields from our baseline. The same step for each of the 6 files, with a subsequent merge of the reduced databases, that enabled the single merged file to be operational in a personal computer running R.

Figure XX: Clean-up of the baseline data to reduced dataset and merge to a single database

![](images/Screenshot%202023-12-05%20155012.png){width="661"}

### 4.2.2 Step 2: Preparation of the Data

After enabling the data to be processed more efficiently with the reduction of the database, the data visualization we planned to represent, requires basically a set of Edges. - see Network Analysis attributes in the previous chapter- This information of two nodes that are connected. In this next step, we are preparing the data to deal as Directional, One Mode and Weighted. Directional, to give us the information who is connected to whom based on the action of one of them. One mode, describing that the two actors connected are the same class, and weighted, due to the need of representing differently, how strong is this connections. We have selected, for the further analysis, to visualize the network of connection of users, based on the replies the user has got from other users. Basically, we want to know who replied to whom and at which frequency.

Figure XX: Screenshot from Twiiter - user JohnTizard replied to JohnAdamsEbble on March, 13th, 2016

[![](images/Screenshot%202023-12-05%20172121.png){width="379"}](https://twitter.com/JohnTizard/status/709084274390126593)

\pagebreak

With the new baseline tweets dataframe, edges_in_reply_to_userdf, our objective is to identify a DIRECTIONAL, ONE MODE and WEIGHTED edge list.

The example below pictures who replied to whom (from, to), counts the number of times this occurs in our data set. A 4th column, sum_weight, gives the information on how many connections does the replied user, 2nd column, has. With this last information, we are able to rank the users most often replied.

![](images/image-159359839.png){width="308"}

![](images/image-1112713168.png)

\pagebreak

### 4.3 Data Vizualisation

### 4.3.1 Step 3: Filter the Edge list with different parameters to create different representations of parts of the sample, restricting the sample:

The subsequent step, enables us to reduce the number of edges and nodes, by using parameters of weight and sum_weight. The following chart has a full representation of nodes, of 563 thousand edges. It is not possible to identify any speficic note or edge.

![](images/image-1974198228.png){width="284"}

Applying the filter to keep only edges with weight bigger than 10 (weight\<0), we avoid from representing the iterations that occurred in a frequency lower than 10 times. The second filter, sum_weight\> 100, we can exclude the replied users that could potentially have one source reply bigger than 10, but not from many users. We aim to exclude the small players from the representation. Note that the sum_weight values, although, filterer, are still kept intact. The calculation of this new column was already generated in step 2.

![](images/image-1566393900.png){width="314"}

\pagebreak

# 5 Results and Evaluation

## 5.1 Extended Data Visualization Representation

### 5.1.1 Step 4: Representation of Networks of Specific Relevant Actors

Using the full sample of 563k edges, we filter only the actors that have replied more than 100 times to a specific user (b\>100). This generates a sample of 50 connections:

![](images/image-1207473979.png){width="512"}

By ranking by frequency they are replied, the 33 replied users:

![](images/image-2030320544.png){width="109"}

Searching for the user *elonmusk* in the previous representation, we identify with whom else are these users strongly connected.

![](images/image-554669405.png){width="393"}

We identify different two clusters with more than one strong actor interconnected:

Cluster 1: [elonmusk(1), Ralvero(6)]

![](images/image-391261657.png){width="451"}

Cluster 2: [HuobiGlobal(9), kucoincom(3), MEXC_Global(10), binance(2)]

![](images/image-1871740596.png){width="297"}

The top 1&6 replied users, *elonmusk* and *Ralvero*, can be segregated in a specific visual represented weighted edges

![](images/image-932350409.png){width="566"}

![](images/image-343931014.png){width="569"}

The cluster 2 [HuobiGlobal(9), kucoincom(3), MEXC_Global(10), binance(2)], can be segregated in a specific visual represented weighted edges.

![](images/image-1086084976.png){width="464"}

![](images/image-1747207806.png){width="499"}

![](images/image-1802802311.png){width="475"}

![](images/image-1186411915.png){width="485"}

\pagebreak

## 5.2 Evaluation

Answer the Questions:

### 5.2.1 Who are these influential users? Are they strongly linked with sustainable finance, or its strong presence in the Social Network blurry the results?

### 5.2.2 What are the hidden factor that make unusual users to interact?

### 5.2.3 Who are the actors contributing to the strenght of this network?

### 5.2.4 What interest do these actors have in the directed user?

### 5.2.5 What interest do these actors have in the directed user?

1 mode - user_pinned_tweet_id

1 mode - user mentioned id (Nested generating a very long Edge DF)

1 mode - source_tweet_author id

2 mode - hashtags

\pagebreak

# 6 Summary and Conclusion

Replication of the steps into other arts of interaction:

Identification of the possible new interections

# 7 Discussion and Outlook for Future Work

# IV. Bibliography

Add packages and libraries resources

# V. Appendix

## Appendix A - Reduction of the original datasets in R

See Appendix A

## Appendix B - Calculation and Visualisation of Edges IN_REPLY_TO

See Appendix B
