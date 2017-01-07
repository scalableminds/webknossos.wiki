#### Find the logged tracing time in an interval and print as CSV

```javascript
var checkForHexRegExp = new RegExp("^[0-9a-fA-F]{24}$");

db.getCollection('timeSpans').find({"timestamp" : {"$gte": 1464530400000, "$lte": 1464539400000}}).forEach(function(el){
    if(el.annotation && checkForHexRegExp.test(el.annotation)){
        var user = db.users.find({"_id" : el._user})
        var annotation = db.annotations.find({"_id": ObjectId(el.annotation)})
        if(user.hasNext() && annotation.hasNext() && annotation[0].typ == "Task"){
            print(user[0].email + ", " + el.time)
        }
    }
})
```
Result
```
marcowerr@gmail.com, 19593
devrimacay@hotmail.de, 67548
o_brandt@hotmail.de, 21971
...
```

### Undelete all tasks by project
```javascript
db.getCollection('tasks').find({"_project" : "XYZ", "isActive" : false}).forEach(function (task) {
  db.annotations.update({"_task" : task._id}, {"$set" : {"isActive" : true}}, {"multi" : true})
});

db.getCollection('tasks').update({"_project" : "XYZ", "isActive" : false}, {"$set" : {"isActive" : true}}, {"multi" : true});
```

### Deactivate all annotations that belong to deleted tasks
```javascript
db.tasks.find({"isActive" : false}).forEach(function(t){
    annotation = db.annotations.find({"isActive" : true, "_task": t._id})
    while (annotation.hasNext()) {
        anno = annotation.next()
        print(t._project + " - " + t._id + " - " + anno._id);
        db.annotations.update({"_id": anno._id}, {"$set" : {"isActive" : false}})
    }
})
```