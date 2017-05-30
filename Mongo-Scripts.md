This serves as a collection of scripts to foster reusing scripts and the creation of new scripts.

#### Find the logged tracing time in an interval and print as CSV

```javascript
var checkForHexRegExp = new RegExp("^[0-9a-fA-F]{24}$");

db.getCollection('timeSpans').find({"timestamp" : {"$gte": 1483727400000, "$lte": 1483877340000}}).forEach(function(el){
    if(el.annotation && checkForHexRegExp.test(el.annotation)){
        var user = db.users.find({"_id" : el._user})
        var annotation = db.annotations.find({"_id": ObjectId(el.annotation)})
        if(user.hasNext() && annotation.hasNext() && annotation[0].typ == "Task"){
            var date = new Date(el.timestamp)
            print(user[0].email + ", " + el.time + ", " + date)
        }
    }
})
```
Result
```
<...>@googlemail.com, 809487, Fri Jan 06 2017 20:15:50 GMT+0100 (CET)
<...>@googlemail.com, 42663, Fri Jan 06 2017 20:15:08 GMT+0100 (CET)
<...>@gmail.com, 30109, Fri Jan 06 2017 20:10:44 GMT+0100 (CET)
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

### Collect tracing time per annotation and update annotation with this time
```javascript
var counter = 0
db.getCollection('annotations').find({"tracingTime" : {$exists : false}, "manualTracingTimeUpdate": {$exists : false}}).forEach(function(a){
    var spans = db.timeSpans.aggregate([
    {"$match": {"annotation": a._id.str}},
    {"$group": {"_id" : a._id, "total" : {"$sum": "$time"}}}])
    if(spans.hasNext()){
        var result = spans.next()
        db.annotations.update({"_id" : result._id}, {"$set" : {"tracingTime" : result.total, "manualTracingTimeUpdate" : true}})
        print("Updated: " + counter++)
    } else {
        db.annotations.update({"_id" : a._id}, {"$set" : {"manualTracingTimeUpdate" : true}})
    }
})
```

### Rename a set of trees
```javascript
function zeroPad(num, zeros) {
  var paddedNum = num.toString();
  while (paddedNum.length < zeros) {
    paddedNum = "0" + paddedNum;
  }
  return paddedNum;
}

db.getCollection('annotations').find({"_task": {"$exists": true}, "_content.contentType": "skeletonTracing"}).forEach(function(an){
   var userQ = db.users.find({"_id" : an._user})
   if(userQ.hasNext()){
     var user = userQ.next()
     var user_name = user["firstName"] + "_" + user["lastName"]
     var treesQ = db.trees.find({"_tracing" : ObjectId(an._content._id), "name": {"$regex": "^Tree[0-9]+$"}})
     while(treesQ.hasNext()){
         tree = treesQ.next()
         treeNum = zeroPad(parseInt(tree["name"].substring(4)), 2)
         name = "task_" + an._task.valueOf() + "_" + user_name + "_" + treeNum
         db.trees.update({"_id" : tree._id}, {"$set": {"name": name}})
     }
   }
 })
```