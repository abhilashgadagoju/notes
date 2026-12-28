```
Kubernetes for diagram refer book and make it digital copy 


	---------------------------------	---------------------------------
	|	------------------------Deployment-----------------------	|
	|	|     -----------	|	|	-------------	|	|
	|	|     |	Pod web |	|	|	|Pod Web    |	|	|
	|	|     |	 App 	|--->External Service<--|App	    |	|	|
	|	|     |	Docker	|(fixed ip for outside)	|Docker	    |	|	|
	|	|     -----------	|traffic|	-------------	|	|
	|	------------------------|-------|------------------------	|
	|				|	|				|
	|				|	|				|
	|	-----------------------StateFul Set----------------------	|
	|	|     -----------	|	|	-------------	|	|
	|	|     |	Pod DB  |--->Internal Service<--|Pod DB	    |	|	|
	|	|     |	  	|(fixed ip for inside)	|	    |	|	|
	|	|     |	Docker	|	|traffic|	|Docker	    |	|	|
	|	|     -----------	| only 	|	-------------	|	|
	|	------------------------|-------|------------------------	|
	|				|	|				|
	|				|	|				|
	|	Node 1			|	|		Node 2		|
	---------------------------------	---------------------------------
	
```

# Components 

1. Node :  physical server or virtual machine   

2. Pod : smallest unit of k8's, abstraction over Containers one pod mostly equals one Container (mostly) you can do two containers also but mostly one pod equals one container   
  
Pod is abstraction over a container is required when you want to replicate, start, stop, delete the container you can do with k8's or kubctl  
  
Each pod gets its own ip address.  
  
If pod restarts new Ip address is assigned to the pod  

3. Service : To overcome a fixed ip address is given to the pod i.e., service 

   External service: Outside traffic can come and access ex for web server Ip

   Internal service :  Outside traffic does not allow to access for DB Server.  
   
4. Ingress : service Ip address for webserver looks like 191.10.9.250:8089 but you need [ibooma.com](http://ibooma.com) this can be achieved by ingress request comes to ingress it will resolve and sent to appropriate pod service  

5. Config Map: It Contains URL of DB. or any Configuration to the pods are given in this file. if your Config has password, then use  

6. Secrets: for username and password   

7. Volumes: you can use named volume or S3 any other storage to store logs or db data etc  

8. Deployment: its blueprint for pods i.e., how web server pods need to be created by replicating to make availability of application 

   Ingress receives the web request and sends it to Service; service is permanent ip for pods, 

   

   now using deployment we are running two pods and two pods have the same ip ie, Services, whenever request received by service, it acts as load balancing and sends requests to anyone Pod among two pods.  
   
9.  Stateful set: now if you want DB pod to be replicated and connect to oracle or mongo db etc if two pods are reading and writing to same db there is a chance of data inconsistency to avoid this inconsistency and creating multiple pods stateful set is used  
  
Deployment are for stateless web applications

   Stateful sets are for state full applications like dbs



# Architecture
