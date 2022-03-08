[You can find the video on youtube here:](https://www.youtube.com/watch?v=1ffBJ4sVUb4)

In his talk "Git for Ages 4 And Up" (OSDC, 2010), Michael Schwern uses Tinker Toys to teach the audience how Git works.

Notes from Git for ages 4 and up:
 
3:16
![image](https://user-images.githubusercontent.com/60520606/157014695-dd1b312e-aeef-4b56-add6-286047a23a6d.png)
 
5:52
![image](https://user-images.githubusercontent.com/60520606/157014763-db0dbd62-3ea5-43a5-b5f4-c1a51b902c30.png)

6:46
![image](https://user-images.githubusercontent.com/60520606/157014917-827f2d31-eb03-4f23-a64f-d05a016b9b9e.png)

git init- initializes a repository
created a .git directory that includes: (nothing else no server etc.)
![image](https://user-images.githubusercontent.com/60520606/157014962-079a1964-d390-40b2-a153-8008dcacd5d5.png)
 
8:28
![image](https://user-images.githubusercontent.com/60520606/157014990-d6ac33fe-5ad6-47d3-9ef2-7d087cd2b193.png)

Add writes to the repository
 
10:33
Comit created a comit object, which has an id. Then, adds labels on it(head and master).
 
![image](https://user-images.githubusercontent.com/60520606/157261687-fd4a47a0-5ed7-4982-a857-3a4c2b49431e.png)
![image](https://user-images.githubusercontent.com/60520606/157261993-8372aefb-4d34-4395-991d-b42ac8b7b4bd.png)
![image](https://user-images.githubusercontent.com/60520606/157262140-ed84e65b-2d38-45f2-a617-c41f7aa28c94.png)

Git add foo (git should take a new copy of this file)
![image](https://user-images.githubusercontent.com/60520606/157262209-2c9c4613-73ca-46cc-a085-2843f0650b39.png)

 
The file is added but all the labels are still down.

Git commit: commited a new object, and moved the labels 
(this is what add and commit does respectively)
  
![image](https://user-images.githubusercontent.com/60520606/157262298-707d3d3d-4f22-40e9-81bf-69f18c3f5701.png)


Branching: 15:52
Git branch feature
Added a new label:” Feature”
![image](https://user-images.githubusercontent.com/60520606/157262361-74946633-153a-4a99-af8b-5f9b16286b5f.png)

 
Git checkout feature: switches which branch (label) it will continue at the next commit (yellow active)
![image](https://user-images.githubusercontent.com/60520606/157262425-b0b961e7-adc9-4678-a7df-b2e11defa7f2.png)


Git add
 
![image](https://user-images.githubusercontent.com/60520606/157262461-ebd6f8fa-3cea-465f-bfc4-f22686470a01.png)

Git commit (head always shows where you have currently checked out)
 
 
 
![image](https://user-images.githubusercontent.com/60520606/157262503-806ee3a8-fa9e-4b06-89c5-75417d6ac6e4.png)
![image](https://user-images.githubusercontent.com/60520606/157262559-0b93f84d-17f0-4ec2-86f8-e93fd8fb358d.png)
![image](https://user-images.githubusercontent.com/60520606/157262573-2d6650a1-19ad-4ec3-9715-57d8949ce63e.png)
![image](https://user-images.githubusercontent.com/60520606/157262597-95de3f67-9320-4e28-bf25-be795a345b50.png)
![image](https://user-images.githubusercontent.com/60520606/157262624-d1275160-65f1-4356-accb-564f5826fda9.png)

 

 
Staging area/ Index/ Cache
       
![image](https://user-images.githubusercontent.com/60520606/157262656-807be4c8-08a0-4885-a7e3-43f10a2d531d.png)
![image](https://user-images.githubusercontent.com/60520606/157262679-f5bc4cb2-cc34-4759-b114-93d3423de5e4.png)
![image](https://user-images.githubusercontent.com/60520606/157262699-1d0609d0-93dc-4e5f-8059-457522f91447.png)
![image](https://user-images.githubusercontent.com/60520606/157262717-6d0e625d-a122-45f0-b19c-8c19861ddc34.png)

Staging area allows you to build up commits 
(staging area is what is being added an ID when committed)






Branching and merging
(remember checkout switches which label “commit” will advance, moves head to that label, updates your working directory)
Basic git workflow:
 
![image](https://user-images.githubusercontent.com/60520606/157262758-68611a46-b956-407a-a7bf-6f8ece6df2bd.png)

23:44
Easier to understand as:
 
![image](https://user-images.githubusercontent.com/60520606/157262785-4bcb39f8-2efe-43de-84ef-e7617d16d7cb.png)

Git checkout master:
 
![image](https://user-images.githubusercontent.com/60520606/157262824-f15fdb61-f77e-49ad-95b6-327715d50fd6.png)

Git merge feature:
 
![image](https://user-images.githubusercontent.com/60520606/157262862-1a4e27ba-22e6-4168-95f0-df94e750441a.png)

