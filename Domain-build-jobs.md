```mermaid  
graph LR;
A(checkout latest develop)-->B{approval validation};
B-->C(checkout parent and dependent MR);
C-->D(Build);
D-->E{build validation};
E-->F{MR validation};
F-->G(merge parent and dependent MR);
G-->H(Archive the build artifacts);
```  
#  Limitations:
* Restrict domains as much as possible.  
* Synchronized planning is needed when MR with cross dependency is delivered. 
* When MR with cross dependency is merged both domain build will be broken until integration job is broken.
