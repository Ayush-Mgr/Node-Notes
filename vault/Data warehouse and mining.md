
Data warehouse  storage of data from multiple process and mining is getting the Intel form the gathered sources 
# Data warehouse
it is basically a cloud or physical storage space of data from many different sources, before getting stored to storage the data gets Extract Transform and Load (ETL) ,then store in warehouse storage structure. and mine the data or analysis for insights 

Extract Transform and Load (ETL) example :
- Oracle Data Integrator (ODI)
- Microsoft SSIS (sql Server Irrigation Services)

Warehouse storage structure example:
- Star Schema and Snowflake Schema
- 
```mermaid
flowchart LR
    subgraph Input
        S1[(Source 1)]
        S2[(Source 2)]
        S3[(Source 3)]
    end

    subgraph DW_Box[Data Warehouse]
        DW[(Various Tools & Softwares)]
    end

    subgraph Output
        O1[(Reporting)]
        O2[(Analysis)]
        O3[(Mining)]
    end

    S1 -->|ETL| DW
    S2 -->|ETL| DW
    S3 -->|ETL| DW

    DW --> O1
    DW --> O2
    DW --> O3
```