Welcome to the todo-mongo-graphql-server wiki!

**How to start mongodb service**

```
sudo  service mongod start
```


**Query todo**
```
curl -XPOST -H "Content-Type:application/graphql"  -d 'query { todos { title } }' http://localhost:8080
```

**Insert todo**
```
curl -XPOST -H "Content-Type:application/graphql" -d 'mutation { add (title: "Buy magic cube") { id, title } }' http://localhost:8080

```