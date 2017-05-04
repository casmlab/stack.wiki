1)While setup make sure you have only 1 python version and not more then 1

2)Mongo Tutorial =  https://docs.mongodb.com/manual/tutorial/

3)  Git tutorial = http://rogerdudler.github.io/git-guide/

If there is an syntax error the apache server will start but the error will **not be present in error.log**.For logical errors you can refer error.log on your local system and the server.

Here when the collector start the data is stored in the json file and when the inserter starts it copies the file from the disk into the mongodb database 

Here ever twiiter term has an unqiue identifier called the term id,and only terms with the id are accessed as we use the term id for lookup in the database