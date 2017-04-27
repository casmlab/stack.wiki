**scp command**

scp username@beckett.casmlab.org:source localdir path

**Group by and aggregration commands,get values with same id_str**

db.tweets.aggregate({$group:{_id:{id_str:"$id_str"},count:{$sum:1},docs:{$push:"$_id"}}},{$match:{count:{$gt:1}}})


**export a collection config to json rogueconfig.json**

mongoexport --db rogueConfig --collection config --out rogueconfig.json



**Finding values using key in mongoDB**

collector name:tweets
here we find all values with the required in_reply_to_user_id,and from the entire dataset only diaply text,username,and skip the 1st 36 and display only 4 values,limit(4)

db.tweets.find({in_reply_to_user_id:NumberLong("824320219866923018")},{text:1,"user.name":1}).limit(4).skip(36).pretty()

**Index Creation**

create index in_reply_to_user_id,index must only be created once,default is unique:false
db.tweets.createIndex({"in_reply_to_user_id":1})

**Drop Index**

db.tweets.DropIndex({"in_reply_to_user_id":1})