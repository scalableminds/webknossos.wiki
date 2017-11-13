This may not be up-to-date. Use with caution!

## Find all users that have open task instances of a given project
```
const project = "L4_chiasma_correction_02_11_2017";

const taskIds = db.getCollection('tasks').find({ _project: project }, { _id: 1 }).map(a => a._id);
const userIds = db.getCollection('annotations').find({ _task: { $in: taskIds }, 'state.isFinished': false, 'isActive': true }, { _user: 1 }).map(a => a._user);
const users = db.getCollection('users').find({ _id: { $in: userIds }}, { email: 1 }).map(a => a.email);
printjson(users);
```