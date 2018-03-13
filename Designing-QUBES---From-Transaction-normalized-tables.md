### This document outlines some of the preliminary work that has to be done before creating QUBES on transaction tables. 

Typically, an ERP or enterprise transaction system stores its data in a highly normalized set of tables. Example: Oracle Applications schemas for finance, POs, Orders etc, SAP business schemas etc. Most companies build a datawarehouse to take data from these transaction systems and create star schema based warehouses that are more suited to business analysis. 

The data warehouse would not only have a more denormalized set of tables, it would also have a cleaner, business centric view of the data. For example, the transaction schema can contain thousands of columns in a fact table but only 200 or so may be relevant for analysis. Further, there may be business logic to treat some transactions in a specific way (business rules that further refine the data). 

SNAP QUBES are sometimes built on transaction schemas directly. In these cases care must be taken to document all the business rules applied at each step of the SNAP Qube creation process. 

The following is a template for documenting some of the decisions made when defining such a QUBE.

Template for Qube documentation 

1. Source data. 

    1. Source Facts/Original tables and their formats( csv/orc/parquet)
    2. Dimension /Lookup Tables ( A list of dimension tables that queries on Sparkline SNAP would touch)

2.  Fact tables

    1.  Are the original fact tables used as is, or is there another table created with filters or other logic to use as the QUBE fact table. 
    2.  Document all differences between original fact tables and new fact tables.

        1.  Logic ( Conversion Timestamps to Date, etc, case and conditional logic on fields)

        2.  File format ( Parquet vs Orc or CSV for example)

        3.  Partitioning strategy and reasons ( if the partitioning scheme for the QUBE Fact table is different form the source tables)


3. Views

Are there any views created that are included in the star schema?

If so, why?

-   What is the logic for the views?

    -   What is the need for views( Could be outer joins or filters for example)

4. What are the tables/views included in the Star schema?

5. What columns are included in the Qube( Mention any specific exclusions/inclusions ) 

Are there high cardinality columns? 

-   How many ? Are these needed? What future optimization can we do based on the "show olap index segments" report.

6. How long does it take to ingest the data - total time and per partition time

7. Where are the key bottlenecks( stages of the ETL)

-   Which stages take a long time

    -   What is the ratio of indexing time to overall time

8. Representative queries
