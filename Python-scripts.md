# Recover user tracing time from timespans and annotation updates
Configure `start` and `end` time stamps (in milliseconds) and provide `users`, `annotations`, `timeSpans` and `annotationUpdates` collections in JSON format.

```python
import json
import datetime
import re
import sys
from itertools import chain

start = 1493589600000 # 2017-05-01
end = 1495490400000 # 2017-05-22

def read_collection(filename):
  count = 0
  collection = {}
  with open(filename) as f:
    for line in f.readlines():
      line = re.sub(r'ObjectId\( "([0-9a-f]*)" \)', r'{ "$oid": "\1" }', line)
      line = re.sub(r'NumberLong\(([\-0-9]*)\)', r'{ "$numberLong": \1 }', line)
      document = json.loads(line)
      documentId = document['_id']['$oid']
      collection[documentId] = document
      count += 1
      if count % 10000 == 0:
        print(count, file=sys.stderr)
  return collection

def timestamps_from_annotationUpdates(annotationUpdates, annotations):
  for annotationUpdate in annotationUpdates:
    annotationId = annotationUpdate['annotationId']
    if not annotationId in annotations:
      continue
    userId = annotations[annotationId]['_user']['$oid']

    if 'timestamp' in annotationUpdate:
      timestamp = int(annotationUpdate['timestamp']['$numberLong'])
    else:
      timestamp = int(annotationUpdate['_id']['$oid'][:8], 16) * 1000
    yield (userId, timestamp)

    for content in annotationUpdate['content']:
      value = content['value']
      if 'timestamp' in value and type(value['timestamp']) is dict and '$numberLong' in value['timestamp']:
        timestamp = int(value['timestamp']['$numberLong'])
        yield (userId, timestamp)

def timestamps_from_timeSpans(timeSpans):
  for timeSpan in timeSpans:
    userId = timeSpan['_user']['$oid']
    start = int(timeSpan['timestamp']['$numberLong'])
    end = int(timeSpan['lastUpdate']['$numberLong'])
    while start <= end:
      yield (userId, start)
      start += 30000
    yield (userId, end)

def extract_timestamps(timeSpans, annotationUpdates, annotations):
  return chain(timestamps_from_timeSpans(timeSpans), timestamps_from_annotationUpdates(annotationUpdates, annotations))

def group_timestamps(timestamps, users):
  grouped = {}
  for (userId, timestamp) in timestamps:
    if not userId in grouped:
      email = users[userId]['email']
      grouped[userId] = {
        "id": userId,
        "email": email,
        "timestamps": [],
        "timeSpans": [],
        "totalTime": 0
      }
    grouped[userId]['timestamps'].append(timestamp)
  return grouped

def build_timeSpans(timestampsByUser):
  for user in timestampsByUser.values():
    ts = sorted(filter(lambda t: t >= start and t < end, user['timestamps']))
    if len(ts) == 0:
      continue
    timespanStart = lastUpdate = ts[0]
    duration = 0
    for t in ts:
      interval = t - lastUpdate
      if interval > 60000:
        user['totalTime'] += duration
        yield (user['email'], duration // 1000, timespanStart)
        duration = 0
        timespanStart = lastUpdate = t
      else:
        duration += interval
        lastUpdate = t
    user['totalTime'] += duration
    yield (user['email'], duration // 1000, timespanStart)

users = read_collection('users.json')
annotations = read_collection('annotations.json')
annotationUpdates = read_collection('annotationUpdates.json').values()
timeSpans = read_collection('timeSpans.json').values()

timestamps = extract_timestamps(timeSpans, annotationUpdates, annotations)
timestampsByUser = group_timestamps(timestamps, users)
builtTimeSpans = build_timeSpans(timestampsByUser)

total = 0
for timeSpan in builtTimeSpans:
  total += timeSpan[1] * 1000
  print('{}, {}, {}'.format(*timeSpan))
```