**Available Methods - [PyEdsby v0.7.1](https://github.com/ctrezevant/PyEdsby/commit/a1b288a2490b7d1046dd467d9c268d9632e53b8b)**

This page documents all methods currently available in the PyEdsby library, their function, and the data they require/return.

For information regarding data that is passed/returned, see [Schemas](https://github.com/ctrezevant/PyEdsby/wiki/Schemas).

PyEdsby is powered by the excellent [python-requests](https://github.com/kennethreitz/requests) library, which is used for all HTTP calls. Because of this, you may also find it useful to review the [requests documentation](http://docs.python-requests.org/en/master/).

# Constructor

  - `Edsby(host='your_hostname.edsby.com' [,optional kwargs])`: Creates an instance of PyEdsby. Requires that you pass the hostname of your Edsby instance in the parameters. You can optionally provide a username and password, headers, cookies, and studentData to the constructor as keyword args.

  ### Constructor kwargs 
  - `host`: The hostname of your Edsby instance (typically `hostname.edsby.com`).
  
  - `headers`: You can pass custom headers for PyEdsby to use instead of the default ones. [More information](http://docs.python-requests.org/en/master/user/quickstart/#custom-headers).

  - `meta`: To save time, you can pass a dict with your Edsby instance metadata here. If you choose to do this, the only required metadata is the NID (e.g. `{'nid': 'your_instance_NID'}`). If not provided, PyEdsby will automatically attempt to retrieve your instance NID. [More information](https://github.com/ctrezevant/PyEdsby/issues/2)

  - `session`: You can pass a custom [Session object](http://docs.python-requests.org/en/master/user/advanced/#session-objects) for PyEdsby to use, if you don't want it to create its own.
  
  - `username`, `password`: If given, your PyEdsby instance will authenticate itself at the time of instantiation. This saves a call to the `login()` method later.


# HTTP Configuration

  - `parseInstanceMetadata()`: Scrape the base Edsby URL for instance metadata (Instance NID, version, base, etc). Returns a dict of useful metadata about your Edsby instance. (See InstanceMeta)

  - `getInstanceMetadata()`: Returns the instance metadata held within the Edsby class. 
  
  - `getSession()`: Retrieves fresh cookies from your Edsby instance each time it's called. Does not overwrite cookies in current use. Useful more or less only as a helper for the `login` method.

  - `endSession()`: Overwrites the current session, which effectively logs the user out.

  - `getHeaders()`: Returns a dict containing the headers currently in use.

  - `setHeaders(headers)`: Allows you to manually set the headers used in every API call, overriding the default set. Useful if you need to imitate a mobile device, or if your instance requires specific/custom headers.

  - `getCookies()`: Returns all of the current session's cookies.

  - `setCookies(cookies)`: Allows for modification of PyEdsby's session cookies, which are initially set automatically by the getSession method. This is useful if you want to open a session once, save its cookies to disk, and load those cookies when your script is run again (skipping another login call, thus saving time). Cookies can be passed to this method as either a cookiejar string or a dict.



# Authentication

  - `login(username='your_username', password='your_password')`: Begins a session and authenticates your user. This is required before calling any other methods. Note that you _will_ have to include your credentials in cleartext here, as Edsby has no way to provision any kind of authentication tokens. This method handles the entire login process for you.

  - `logout()`: Overwrites the session and clears all authentication keys/student metadata, which deauthenticates your session (effectively logging you out).

  - `getauthData(loginData)`: Retrieves a variety of authentication data from Edsby (server nonces, keys, etc), which are then used by sendAuthenticationData to complete user authentication.

  - `sendAuthenticationData()`: This is the final step in the authentication process, which completes user login, authenticating the session and returning student metadata from Edsby. Must have authData first.



# User Metadata

  - `getStudentData()`: May be used to retrieve student metadata (nid, unid, name, and so on).

  - `setStudentData(studentData)`:  Can be used to modify the internally held student metadata.

  - `clearStudentData()`: Clears all internally held student data.

  - `getBootstrapData()`: In a browser, this API call would bootstrap the web app. Here, however, we need only call it update our session state from Edsby's point of view. This has a lot of UI related metadata, though I haven't explored it in detail.

  - `getBaseStudentData()`: This is some kind of required API call, which returns a wealth of metadata about the student as a whole, including classes. It also happens to be another thing I haven't explored in great detail.

  - `getStudentNotifications()`: Retrieves all current/pending notifications for the student.

  - `getAccountSettings()`:  Returns the currently active account settings for the user.

  - `getStudentPersonalInfo()`: Returns personal information about the student, including their full name, phone number, address, and registered parents.

  ### User Calendars

  - `getCalendarData()`: Returns all available calendar data (due/overdue assignments, events, schedules).

  - `getClassCalendar(classNID)`: Course calendar- returns calendar entries for the specified course.

  - `getCalendarDueAssignments()`: Get calendar entries for all upcoming due assignments.

  - `getCalendarOverdueAssignments()`: Get calendar entries for currently overdue assignments.

  - `getCalendarEvents()`: Get all available calendar events.

  - `getCalendarSchedules()`: Returns calendar entries containing school scheduling information.


  ### User Class Metadata 

  - `getCurrentClasses()`: returns a parsed dict containing data about the classes the user is currently enrolled in, following the ClassList schema for this.

  - `getPastClasses()`: returns the dict from getAllClasses, but filters the currently enrolled classes from it.

  - `getAllClasses()`: Returns a parsed list of all available classes, both current and previous. Returns dict formatted with the ClassList schema.

  - `getClassIDList()`: **[deprecated]** Returns a parsed list of all available classes. Use `getAllClasses` instead. Shim starting in v0.5.

  - `getCurrentClassNIDList()`: returns a list of NIDs for currently enrolled classes.

  - `getAllClassNIDList()`: returns a list of NIDs for all available classes.

  - `getPastClassNIDs()`: returns a list of NIDs for classes you are no longer enrolled in.



# Class Data
These methods enable you to retrieve data about your Edsby courses (including your averages, assignments, and rosters), as well
as interact with the course feed. 

  - `getClassPlan(classNID)`: Course assignment outline, shows upcoming and historical assignments for the course.

  - `getClassCalendar(classNID)`: Course calendar- returns calendar entries for the specified course.

  - `getRawClassData()`: Returns all raw class data.

  - `getRawCurrentClassData()`: Returns raw data about current classes.


  ### Class Averages
  Retrieve your class average for a specific course, or all of them at once. 

  - `getClassAverage(classNID)`: Returns your current average for the given class NID (e.g. 97.4). If none exists, it returns an empty string.

  - `getCurrentClassAverages()`: retrieves class averages for currently enrolled classes only.

  - `getAllClassAverages()`: Retrieves all available averages for all classes you're enrolled in. Returns a dict similar to `getClassIDList`, but with an added averages property.


  ### Class Assignments 
  Various methods for retrieving assignment data from one or more of your classes. 

  - `getClassAssignmentMetadata(classNID)`: Returns an object containing all assignment metadata for a specified course, ordered by RID This includes the NID, RID, and weighting (points possible) of the assignments, but not your score. Helper method to `getClassAssignmentList`.

  - `getClassAssignmentScores(classNID, classRID)`: Returns an object containing all assignment scores for a specified course, ordered by NID This includes the NID and points earned on the assignment, but nothing else. Helper method to `getClassAssignmentList`.

  - `getMixedFormatClassAssignmentScores(classNID, classRID)`: Returns an object containing all assignment scores for a specified course, ordered by NID, This includes the NID and points earned on the assignment, but nothing else. This is different from getClassAssignmentScores in that it does not return all scores, and does so in a mixed format where score might be a letter grade, or it could be a JSON string that we have to parse into a string before reading. `getClassAssignmentList` can handle and process data returned from both of these endpoints.

  - `getClassPublishedAssignments(classNID, classRID)`: Returns an array of NIDs for assignments that have been published (e.g. are visible) for a given course.

  - `getClassAssignmentList(classNID, classRID)`: Gathers all available, published assignment data from a specified class, and computes scores for each. Returns an object with all available data about the assignments (including a computed percentage), ordered by NID:

  - `getHumanReadableAssignmentSummary(classNID, classRID)`: Returns a dict with a basic summary of assignments and their grades for a given course (e.g "human name": "percentage").

  - `getRawClassAttendenceRecords(classID)`: Retrieves raw, unformatted attendance records from the specified class. I haven't tried to parse these yet.


  ### Class Rosters
  Retrieve class rosters for a specific course, all your courses, or only your current courses.

  - `getClassmates(classNID)`: Returns a list of all member students of a class. Say hi to your classmates!

  - `getCurrentClassRosters()`: returns roster information for all currently enrolled classes.

  - `getAllClassRosters()`: This function calls getClassIDList and adds all available roster information from each class to it.


  ### Class Feeds
  These methods may be used to interact with the class feed, enabling you to post messages/replies, like posts, as well as
  posting or downloading files.

  - `getClassFeed(classNID)`: Retrieves the feed of all assignments and messages posted in the class.

  - `postMessageInClassFeed(classNID, message)`: Posts a message in the class feed. This takes a dict called message, which looks like this:

  - `postReplyInClassFeed(classNID, message)`: Posts a reply to a message in the class feed. This takes a dict called message, which looks like this:

  - `likeItemInFeed(classNID, feedItemNID, feedItemRID)`: Likes an item with the given NID/RID in the feed for a class.

  - `postFileInClassFeed(classNID, message, fileName, filePath)`: Posts a message with an accompanying file in the class feed. This takes a dict called message, which looks like this:

  **Note:** As of right now, this method doesn't actually work. There's some kind of issue with including the cookies in the multipart form data that causes Edsby to complain.

  - `getAttachmentMetadata(feedItemNID, attachmentNID)`: Retrieves metadata about files attached to feed items, should they be present. If Edsby complains, call `getClassFeed` before using this function.

  - `getAttachmentDownloadURL(classNID, feedItemNID, feedItemRID, attachmentNID)`: Generates the URL to download a particular file from Edsby, as such URLs are long and verbose. Helper function to downloadAttachment. Useful if you want to handle file downloading in another application (If you do, make sure you also take the session cookies with you).

  - `downloadAttachment(classNID, feedItemNID, feedItemRID, attachmentNID, filePath)`: Downloads an attachment from Edsby to the specified local path. You could, for example, check a courses' feed at a regular interval, and then download any new files attached to new posts.

  ### URL Metadata
  If you're attaching a link to a post you're making in a class feed, use these methods to include it in your submission. This
  will allow Edsby to generate a link preview along with your message.

   - `scrapeURLMetadata(classNID, url)`: - Calls Edsby's builtin webpage metadata scraper,
  returns a dict of website metadata

  - `formatURLMetadata(metadata)`: - Metadata dict must be converted to a specific
  format before being included in the message dict.

  - getFormattedURLMetadataString(classNID, url) - This method retrieves URL metadata, converts the dict to the proper format, and then returns the formatted dict as a string, because Edsby expects the URL metadata passed in the message dict to be a string.


# Direct Messages 
Use these methods to get and send direct messages. 

  - `getDirectMessages()`: Returns ALL direct Edsby messages from your inbox.

  - `sendDirectMessage(message)`: Sends a direct message to a specified user the message dict passed to this method should be structured like so:

  - `lookUpMessageRecipient(query)`: Allows you to search for any higher level user (teacher, administrator) whose name matches or contains a particular string.


