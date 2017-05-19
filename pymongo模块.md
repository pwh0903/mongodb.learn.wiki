# MongoDB

# database >> collection >> document

pip install pymongo

from pymongo import MongoClient

# 连接客户端,默认本地,27017端口
client = MongoClient()
db = client.db_name
coll = db.coll_name

# 插入数据, insert_one(), insert_many()
result = coll.insert_one(some_data)
result.inserted_id

# 查找数据
# 查找集合中所有文件
cursor = coll.find()
for res in cursor:
	print res

# 指定查询条件
query = { field1: value1, field2: value2}
cursor = coll.find(query)

# 子文件查询
query = { field1.con1: value1}
cursor = coll.find(query)

# 带条件, $gt $lt
query = {"grades.score": {"$gt": 30}}

# 组合查询
and_query = { field1: value1, field2: value2}
or_query = {"$or": [{field1: value1}, {field2: value2}]}

# 结果的排序 sort() 接收一个列表
# 升序pymongo.ASCENDING 降序pymongo.DESCENDING 
coll.find().sort([(field1, pymongo.ASCENDING), (field2, pymongo.DESCENDING)])

# 更新数据 update_one() update_many(), 第一个参数为条件,第二个参数为
condition = {"name": "pwh"}
update_query = {
	"$set": {
		"job": "some job",
	},
	"$currentData": {"lastmodified": True}		
}
result = coll.update_one(condition, update_query)
result.matched_count
result.modified_count

# 替换文件 replace_one() 除了_id以外的内容全部替换
condition = {"name": "pwh"}
data = {field1: value1}
result = coll.replace_one(condition, data)

# 删除数据 delete_one() delete_many()
result = coll.delete_many(query)
result.deleted_count

# 删除所有数据
result = coll.delete_mant({})

# 删除集合
coll.drop()

# index 可以提高操作效率 create_index()
coll.create_index()

# 根据单field创建index
coll.create_index([(field1, pymongo.ASCENDING)])

# 创建一个组合index
coll.create_index([(field1, pymongo.ASCENDING), (field2, pymongo.DESCENDING)])