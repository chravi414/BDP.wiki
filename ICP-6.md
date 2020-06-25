# BDP ICP 6 - Solr

In this ICP we worked on Solr and executed the different queries on the two datasets - Films and Books.

## Film Dataset

### 1) Creating the Instance

    solrctl instancedir --generate /tmp/films
    
    cd /tmp/films/conf
	
    gedit /tmp/films/conf/schema.xml

### 2) Creating the Collection

	solrctl instancedir --create films /tmp/films

	solrctl collection --create films

### 3) Queries:

	a) Word Matching - name : Park

![1_1](https://github.com/chravi414/BDP/blob/master/ICP6/Output/1.png)

	b) Wildspace Match - name : ?ark

![1_2](https://github.com/chravi414/BDP/blob/master/ICP6/Output/2.png)

	c) Proximity Query - name : "Alone dark"~2 // Shows the result with name contains alone and dark words separated by a distance of 2.

![1_3](https://github.com/chravi414/BDP/blob/master/ICP6/Output/3.png)

	d) Range Query - initial_release_date: [2003-10-10 TO 2004-10-10] 

![1_4](https://github.com/chravi414/BDP/blob/master/ICP6/Output/4.png)

	e) Fuzzy Logic - name: dark~ // displays the results with name matches any of these characters

![1_5](https://github.com/chravi414/BDP/blob/master/ICP6/Output/5.png)

## Books Datset

### 1) Creating the Instance
        
        solrctl instancedir --generate /tmp/books

	cd /tmp/books/conf
		
	gedit /tmp/books/conf/schema.xml


### 2) Creating Collection 

	solrctl instancedir --create books /tmp/books

	solrctl collection --create books

### 3) Queries

	a) Word match - cat : book

![2_1](https://github.com/chravi414/BDP/blob/master/ICP6/Output/6.png)

	b) Range Match - price : [6 TO 7]

![2_2](https://github.com/chravi414/BDP/blob/master/ICP6/Output/7.png)

        c) Facet Query - 
		
		inStock : false
		facet field : inStock // it display the count of each value in the result query

![2_3_1](https://github.com/chravi414/BDP/blob/master/ICP6/Output/8_1.png)

![2_3_2](https://github.com/chravi414/BDP/blob/master/ICP6/Output/8_2.png)

	d) Logical comparison - genre_s: fantasy AND inStock : true AND price: [7 TO 8]

![2_4](https://github.com/chravi414/BDP/blob/master/ICP6/Output/9.png)

	e) Specific fields Query - 

		genre_s: scifi 
	        f1 : cat, author, price 

![2_5](https://github.com/chravi414/BDP/blob/master/ICP6/Output/10.png)