
user表： 
 
**name** varchar(15)  NN UQ  
**pwMd5** varchar(25)  NN  
**email** varchar(45)  PK NN  
**pNum** bigint  
**age** int  
**gender** varchar(6)  
**regDate** timestamp  NN  
**summary** varchar(512)  



book表： 
 
**id** varchar(16)  PK NN UQ  
**title** varchar(64)  NN  
**author** varchar(45)  NN  
**summary** varchar(10240)  
**coverPath** varchar(120)    
**publishDate** date   

comment表:  

**id** varchar(16)  PK NN UQ  
**time** timestamp  NN  
**submitter** varchar(45)  NN  
**bookId** varchar(16) NN Foreign Key(book.id)  
**content** varchar(360) NN
 
别的表后续更新