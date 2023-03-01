Cluster Software CI&CD  
 ```mermaid  
graph TD;  
turing--> integration;  
dijkstra-->integration;  
integration-->release;  
```` 
```mermaid 
RTE MR parent-->SWC MR dependent; SWC Team pulls RTE MR and stubs CDD and BSW APIs for local testing and raise MR for SWC content  
RTE MR parent-->BSW MR dependent; BSW Team pulls RTE MR and stubs SWC and CDD APIs for local testing and raise MR for BSW content  
RTE MR parent-->CDD MR dependent; CDD Team pulls RTE MR and stubs SWC and BSW APIs for local testing and raise MR for CDD content 
```` 

 

  

