# **Zoom Application**

## **Aim Of Project**

The aim of this project is dealing basic CRUD operations of a zoo and getting reports about the zoo.

## **ASSUMPTIONS**

The assumptions are given below; 

1. An animal could be located in a room or not
2. An animal could be located in its favorite room or not
3. An animal could be stay in a room whether it is happy or not
4. Each room has a capacity and if a room is full then a new animal could not stay in that room
5. Animal favorite room changes should be implemented but not implemented

## **TECHNOLOGY STACK**

* Java 8
* Java NIO
* Spring Boot 2
* Cron
* JPA
* Hibernate
* Gradle
* AOP
* JSON


## **WHAT HAVE BEEN DONE IN PROJECT**

1. CRUD Operations for Animal and Room
2. Animal Place/Remove/Transfer operations in||from a room
3. Assign/Unassign a room as favorite for an animal
4. A detailed report api for zoo;
    * Get All Animals in Zoo Order By Name/CreateDate Ascending and Descending order
    * Get All Animals in a Room Order By Name/CreateDate Ascending and Descending order 
    * List of Favorite Rooms of an Animal
    *  **Happy Animal Report**

5. Dockerized Application
6. Using Swagger, Generate Api Documentation It can be reach from  /v2/api-docs
7. The application may be tested via Swagger Panel. It can be reach from /swagger-ui.html#/

 