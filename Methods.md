**Available Methods - PyEdsby v0.1**

This page documents all methods currently available in the PyEdsby library, their function, and the data they require/return. 

- `Edsby(host=your_instance.edsby.com)`: Creates an instance of PyEdsby. Requires that you pass the hostname of your Edsby instance in the parameters. You can optionally provide a username and password, headers, cookies, and studentData to the constructor as keyword args.

- `login(username='your_username', password='your_password')`: Begins a session and authenticates your user. This is required before calling any other methods. Note that you _will_ have to include your credentials in cleartext here, as Edsby has no way to provision any kind of authentication tokens. This method handles the entire login process for you.

- `logout()`: Overwrites the session and clears all authentication keys/student metadata, which deauthenticates your session (effectively logging you out).

- `setHeaders(headers)`: Allows you to manually set the headers used in every API call, overriding the default set. Useful if you need to imitate a mobile device, or if your instance requires specific/custom headers.

- `getHeaders()`: Returns a dict containing the headers currently in use.

- `setCookies(cookies)`: Allows cookies to be manually set or modified (initially set automatically by the getSession method). This is useful if you want to open a session once, save its cookies to disk, and load those cookies when your script is run again (skipping another login call, thus saving time). 

- `getCookies()`: Returns all of the current session's cookies. 

- `getStudentData()`: May be used to retrieve student metadata (nid, unid, name, and so on).

- `setStudentData(studentData)`:  Can be used to modify the internally held student metadata.

- `clearStudentData()`: Clears all internally held student data.

- `getSession()`: Retrieves fresh cookies from your Edsby instance each time it's called. Does not overwrite cookies in current use. Useful more or less only as a helper for the `login` method.

- `endSession()`: Overwrites the current session, which effectively logs the user out.

- `getauthData(loginData)`: Retrieves a variety of authentication data from Edsby (server nonces, keys, etc), which are then used by sendAuthenticationData to complete user authentication.

- `sendAuthenticationData()`: This is the final step in the authentication process, which completes user login, authenticating the session and returning student metadata from Edsby. Must have authData first.

- `getBootstrapData()`: In a browser, this API call would bootstrap the web app. Here, however, we need only call it update our session state from Edsby's point of view. This has a lot of UI related metadata, though I haven't explored it in detail.

- `getBaseStudentData()`: This is some kind of required API call, which returns a wealth of metadata about the student as a whole, including classes. It also happens to be another thing I haven't explored in great detail.

- `getRawClassData()`: Returns raw class data, which looks like this:

```
"r<course RID>": {
    "nodetype": 3,
    "Title": "<human readable name>",
    "reltype": 12,
    "value": someValue,
    "nodesubtype": 2,
    "course": {
        "class": {
            "text": {
                "line2": {
                    "code": "<course code>",
                    "name": "<teacher name>"
                },
                "line1": "<human readable name>"
            }
        },
        "basic": {
            "text": {
                "line1": "<course code>"
            }
        }
    },
    "nid": <course NID>,
    "rid": <course RID>
}
```

- `getClassIDList()`: Returns a parsed list of all available classes, with each entry appearing like so:

```
"Class NID": {
    "human_name": "Class Name",
    "rid": Class RID,
}
```

- `getClassAverage(classNID)`: Returns your current average for the given class NID (e.g. 97.4). If none exists, it returns an empty string.

- `getAllClassAverages()`: Retrieves all available averages for all classes you're enrolled in. Returns a dict similar to `getClassIDList`, but with an added averages property.

```
"<Class NID>": {
    "human_name": "<Class Name>",
    "rid": <Class RID>,
    "average": <Current Average>
}
```
- `getClassAssignmentMetadata(classNID)`: Returns an object containing all assignment metadata for a specified course, ordered by RID This includes the NID, RID, and weighting (points possible) of the assignments, but not your score. Helper method to `getClassAssignmentList`.

- `getClassAssignmentScores(classNID, classRID)`: Returns an object containing all assignment scores for a specified course, ordered by NID This includes the NID and points earned on the assignment, but nothing else. Helper method to `getClassAssignmentList`.

- `getMixedFormatClassAssignmentScores(classNID, classRID)`: Returns an object containing all assignment scores for a specified course, ordered by NID, This includes the NID and points earned on the assignment, but nothing else. This is different from getClassAssignmentScores in that it does not return all scores, and does so in a mixed format where score might be a letter grade, or it could be a JSON string that we have to parse into a string before reading. `getClassAssignmentList` can handle and process data returned from both of these endpoints.

- `getClassPublishedAssignments(classNID, classRID)`: Returns an array of NIDs for assignments that have been published (e.g. are visible) for a given course.

- `getClassAssignmentList(classNID, classRID)`: Gathers all available, published assignment data from a specified class, and computes scores for each. Returns an object with all available data about the assignments (including a computed percentage), ordered by NID:

```
"<NID>": {
    "sdate": "<guess: share date(?)>",
    "graded": <1 or 0, whether assignment was graded>,
    "weighting": <maximum possible points for assignment>,
    "rid": <assignment RID>,
    "state": "0", <- dunno what this is for
    "score": <number of points earned on an assignment>,
    "noavg": false, <whether or not the score was averaged?>
    "scheme": "gs_outof",  <maybe if assignments are points possible/max score?>
    "type": "0", <- dunno what this is for
    "columns": "{\"0\":80}",  <- dunno what this is for
    "fraction": "number/1", <- dunno what this is for. number looks like an NID(?)
    "summative": "1", <- dunno what this is for
    "nid": <assignment NID>,
    "cdate": "<guess: created date(?)>",
    "date": "<guess: date grade was entered(?)>",
    "esubmit": <0 or 1, guess: whether assignment was electronically submitted(?)>,
    "nodetype": 6, <- dunno what this is for
    "name": "<human name>",
    "thread": <same as NID>,
    "nodesubtype": 3, <- dunno what this is for
    "scorePercentage": <computed score percentage>,
    "published": "<1 or 0: true or false if assignment was published>"
}
```

- `getHumanReadableAssignmentSummary(classNID, classRID)`: Returns a dict with a basic summary of assignments and their grades for a given course (e.g "human name": "percentage").

- `getRawClassAttendenceRecords(classID)`: Retrieves raw, unformatted attendance records from the specified class. I haven't tried to parse these yet.

- `getClassmates(classNID)`: Returns a list of all member students of a class. Say hi to your classmates!

- `getAllClassRosters()`: This function calls getClassIDList and adds all available roster information from each class to it.

- `getClassFeed(classNID)`: Retrieves the feed of all assignments and messages posted in the class.

- `getClassCalendar(classNID)`: Course calendar- returns calendar entries for the specified course.

- `getClassPlan(classNID)`: Course assignment outline, shows upcoming and historical assignments for the course.

- `getStudentNotifications(self)`: Retrieves all current/pending notifications for the student.

- `getCalendarData(self)`: Returns all available calendar data (due/overdue assignments, events, schedules).

- `getCalendarDueAssignments(self)`: Get calendar entries for all upcoming due assignments.

- `getCalendarOverdueAssignments(self)`: Get calendar entries for currently overdue assignments.

- `getCalendarEvents(self)`: Get all available calendar events.

- `getCalendarSchedules(self)`: Returns calendar entries containing school scheduling information.

- `getDirectMessages(self)`: Returns ALL direct Edsby messages from your inbox.

- `sendDirectMessage(message)`: Sends a direct message to a specified user the message dict passed to this method should be structured like so:

```
{
    'nodetype': 4.0,
    'to': NID of user,
    'body': message text,
    'media-fill-include-integrations-integrationfiledata': file data(?),
    'media-fill-include-integrations-integrationfiles': more file data?
}
```

- `lookUpMessageRecipient(query)`: Allows you to search for any higher level user (teacher, administrator) whose name matches or contains a particular string.

- `postMessageInClassFeed(classNID, message)`: Posts a message in the class feed. This takes a dict called message, which looks like this:

```
{
    'text': '<the message text>',
    'url': '<an optional URL, shows up as a hyperlink in Edsby>',
    'pin': 8,
    'nodetype': 4,
    'node_subtype': 0,
    'filedata': '',
    'files': '',
}
```

- `postReplyInClassFeed(classNID, message)`: Posts a reply to a message in the class feed. This takes a dict called message, which looks like this:

```
{
    'text': '<the message text>',
    'url': '<an optional URL, shows up as a hyperlink in Edsby>',
    'pin': 8,
    'nodetype': 4,
    'node_subtype': 23,
    'filedata': '',
    'files': '',
    'parent_nid': <parent feed item NID>,
    'parent_rid': <parent feed item RID>
}
```

- `postFileInClassFeed(classNID, message, fileName, filePath)`: Posts a message with an accompanying file in the class feed. This takes a dict called message, which looks like this:

```
{
    'text': '<the message text>',
    'url': '<an optional URL, shows up as a hyperlink in Edsby>',
    'pin': 8,
    'nodetype': 4,
    'node_subtype': 0,
    'filedata': '',
    'files': '',
}
```

**Note:** As of right now, this method doesn't actually work. There's some kind of issue with including the cookies in the multipart form data that causes Edsby to complain.

- `likeItemInFeed(classNID, feedItemNID, feedItemRID)`: Likes an item with the given NID/RID in the feed for a class.

- `getAttachmentMetadata(feedItemNID, attachmentNID)`: Retrieves metadata about files attached to feed items, should they be present. If Edsby complains, call `getClassFeed` before using this function.

- `getAttachmentDownloadURL(classNID, feedItemNID, feedItemRID, attachmentNID)`: Generates the URL to download a particular file from Edsby, as such URLs are long and verbose. Helper function to downloadAttachment. Useful if you want to handle file downloading in another application (If you do, make sure you also take the session cookies with you).

- `downloadAttachment(classNID, feedItemNID, feedItemRID, attachmentNID, filePath)`: Downloads an attachment from Edsby to the specified local path. You could, for example, check a courses' feed at a regular interval, and then download any new files attached to new posts. 
