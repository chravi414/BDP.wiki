### Cassandra

In this ICP, we worked on Cassandra and executed queries on the datasets using cql.

1) Starting CQL shell: 

    Once the cassandra is downloaded amd added the CASSANDRA HOME to path, we need to run the following commands (once navigated to bin folder of cassandra) to start the shell.

     cassandra.bat -f

     cqlsh

![1](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(49).png)

## Employee Dataset

1) Created Keyspaces "icp7"

        cqlsh> create keyspace icp7 with replication={'class':'SimpleStrategy', 'replication_factor':1};

2) See the list of Keyspaces

        cqlsh> DESC KEYSPACES;

3) Switch the keyspace

        cqlsh> USE icp7;

![2](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(29).png)

4) Creating table Employees

        cqlsh> create table icp7.employees (employee_id int, department text, lastname text, years_with_company int, hiredate date, jobtitle text, salary int, managerid int, primary key(employee_id));

5) Copying data into table

        cqlsh:icp7> copy employees (employee_id,department,lastname,years_with_company,hiredate,jobtitle,salary,managerid) from 'E:\UMKC\Summer Sem\BDP\ICP7\employee_entries.csv' with delimiter='|' and HEADER=true;

![2](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(32).png)

![3](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(33).png)

6) Query-1:

        cqlsh:icp7> select employee_id, lastname, jobtitle, hiredate from employees;

![4](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(34).png)

7) Query-2:

        cqlsh:icp7> select lastname, salary from employees where jobtitle='clerk' allow filtering;

![5](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(35).png)

8) Query-3:

        cqlsh:icp7> select lastname, jobtitle, salary from employees where hiredate = '2000-02-18' allow filtering;

![6](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(36).png)

9) Query-4:

        CREATE FUNCTION IF NOT EXISTS calculateAnnual (input int) CALLED ON NULL INPUT RETURNS int LANGUAGE java AS 'return Integer.valueOf(input.intValue() * 12)';

        cqlsh:icp7> select lastname, calculateAnnual(salary) as AnnualSalary from employees;

![7](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(39).png)

10) Query-5:

       cqlsh:icp7> select lastname, salary, managerid from employees where salary = 45000 allow filtering;

![8](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(38).png)


## Bonus


Query 1:

       cqlsh:icp7> create function if not exists convertName (name text) called on null input returns text language java as 'return name.substring(0, 1).toUpperCase() + name.substring(1);';

       cqlsh:icp7> CREATE CUSTOM INDEX lastname_prefix_idx ON employees (lastname) USING 'org.apache.cassandra.index.sasi.SASIIndex' WITH OPTIONS = {'mode': 'PREFIX', 'analyzer_class': 'org.apache.cassandra.index.sasi.analyzer.StandardAnalyzer', 'case_sensitive': 'false'};

       cqlsh:icp7> select convertName(lastname) from employees;


       CREATE FUNCTION IF NOT EXISTS len (name text) CALLED ON NULL INPUT RETURNS int LANGUAGE java AS 'return name.length();';

![9](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(40).png)

![10](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(41).png)

![11](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(42).png)


Query 2:

      create table icp7.books (book_id int, category text, title text, author text, publisher text, pub_date date, number_pages int, primary key(book_id));

      copy books (book_id, category, title, author, publisher, pub_date, number_pages) from 'E:\UMKC\Summer Sem\BDP\ICP7\book_entries.csv' with delimiter='|' and HEADER=true;

      cqlsh:icp7> select * from books;

      cqlsh:icp7> select * from books where pub_date > '2013-08-10' and pub_date < '2014-09-30' allow filtering;

      cqlsh:icp7> select * from books where number_pages > 500 allow filtering;

![12](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(43).png)

![13](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(44).png)

![14](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(45).png)

![15](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(46).png)

![16](https://github.com/chravi414/BDP/blob/master/ICP7/Outputs/Screenshot%20(47).png)

