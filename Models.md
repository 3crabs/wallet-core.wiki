# Flow
id serial pk
amount number
date timestamp
-----------------
categoryId number

# Category
id serial pk
name string
profit boolean
-----------------
parentId number (categoryId)