# Basic Bioinfo Review
## Abstraction
### Objective
1. Review concept of abstraction
**estimated duration**: 0.5hr **Took**: 0.5hr

### Procedure
1. Read through the pdf
- abstracting biology
> concepts maps to biological entities in a meaningful way in computer. <br>
> work on its representation <br>
- entity- abstraction
> Polymer: 20 letter AA codes <br>
> Molecular conformational XYZ coordinates <br>
> Molecular interaction: Node-edge Graphs <br>
> Function: Ontology, DAG <br>
> Taxonomy: Hierarchy <br>
> Evolutionary relationship: tree <br>
- Ontology 
> set of terms and set of relationships


### Conclusion
Abstraction is reviewed

## Storing data
### Objective
1. Review concept of storing data especially how to store data using R
**estimated duration**: 0.5hr **Took**: 0.5hr

### Procedure
1. Read through the pdf
- data format
> fasta
* * flat file format
* * strings
> GenBank
* * GenBank flat file format
> XML
* * self-describing data format
> JSON
* * like a dictionary in python
2. Read through the web page
- Using R
* * we can construct using dataframe and `rbind() `
- using SQL

### Conclusion
Storing data using dataframe using R is reviewed

## Database
### Objective
1. Review concept of database
2. Explore current database
**estimated duration**: 0.5hr **Took**: 0.5hr

### Procedure
1. Read through the pdf
3 types of users
normal user: GUI
Applications: need interfaces supporting automated, multiple queries
- Information system
- - has stable accession keys for crossreferencing
database administrator:
* components
* * query system: evaluate querys and tranlsate to storage
* * storage management: transaction of data, add data, modification.
* * * ACID requirement
* * * * Atomicity: transaction either succeed or fail no inbetween
* * * * Consistency: every transcation will bring database from 1 valid state to another valid state
* * * * Isolation: if multiple transaction performed concurrently, final state must be the same as if they are executed in sequence.
* * * * Durability: system tolerates crashes and power loss
* * * * example of such system: PostgreSQL and MySQL
* * data
* * * data objects, index table for fast retrieval, stored procedures for storing database operation scripts, data dictionary with user login and privilege info , statistics
types
- Primary database: archives of experimental results
- secondary database: curate compilations and interpretation.



### Conclusion
Storing data using dataframe using R is reviewed