Jeg lærte omkring hvordan man brugte SQL sproget og værktøjek (SSMS). Det var ting så som hvordan man oprettede en database, insert, select, delete og update. 

# ERD

Hvad er et ERD, et ERD eller E/R Diagram er et diagram der fremviser hvordan en database vil se ud I UML form
![ERDVaskeri](https://user-images.githubusercontent.com/111486419/234277805-7bce7c0c-9537-476d-8298-816d097a9fa5.png)


# Hvad jeg lærte i SQL faget

Primary key eller primærnøgle bruges til at identificere noget i en tabel, sådan hvis 2 ting hedder det samme så bliver der ikke forvirring på dem får vær af dem et ID vær

Foreign key eller fremmednøgle er en column som henviser til en anden tabel hvor som den tidligere foreign key er en primary key

# SQL Værdier 
![VærdiNoter](https://user-images.githubusercontent.com/111486419/234269248-b5eda831-fd94-4b83-a805-29bac6f2f09a.png)


# Exempler på nogen kommandoer:
GO: Man bruger 2 GO for at signalere hvad for nogen kommandoer der skal starte. 

USE: Man bruger USE til at vælge en database.

CREATE: Man kan bruge CREATE til mange ting, såsom til at lave en database "CREATE DATABASE Navn"

Transtaction: Bruger man hvis man vil gerne gøre noget men man er ikke sikker, så man kan starte med at lave en "[BEGIN TRANSACTION](https://github.com/NickDieni/H1-Viden/blob/dbf127edb848d024ea30f4737d0b882e962f08a4/BBBNick464c.sql#L80)" og skrive ind en UPDATE eller INSERT og hvis man executer then så vil den ændre på tabel men ikke fuldkommen, det er først når man skriver "[COMMIT TRANSACTION](https://github.com/NickDieni/H1-Viden/blob/dbf127edb848d024ea30f4737d0b882e962f08a4/BBBNick464c.sql#L82)" at det træder i kraft.

## Joins
Inner join: Man vælger nogen ting som skal blive valgt, og de ting vil blive fremvist I et tabel

Outer join: De ting man ikke vælger i et join bliver vist frem, kort sagt det er det omvendte af inner join resultatet 
![Joins](https://user-images.githubusercontent.com/111486419/234275074-39866f49-5399-4c65-b2ea-f283ac75983a.png)


Her er et eksempel på noget vi har lavet på H1 med SQL [klik her](https://github.com/NickDieni/H1-Viden/blob/main/BBBNick464c.sql)