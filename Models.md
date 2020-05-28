# Flow
  - id serial pk
  - amount number
  - date timestamp
  - categoryId
  - userId

# Category
  - id serial pk
  - name string
  - profit boolean
  - parentId (categoryId)
  - userId

# User
  - id serial pk
  - name string