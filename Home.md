Cluster Software CI&CD  
 ```mermaid  
graph TD;  
turing--> integration;  
dijkstra-->integration;  
integration-->release;  
```` 
```mermaid 
graph TB;  
checkout latest develop--> approval validation;  
approval validation--> checkout parent and dependent MR;  
checkout parent and dependent MR--> build;  
build--> build validation;  
build validation--> MR validation;  
MR validation--> Merge parent and dependent MR;    
merge parent and dependent MR--> Archive the build artifacts;
```` 

 

  

