## Notes on Edsby's API

_A dictionary of terms, as well as some things I've noticed while reverse-engineering_

Use this in conjunction with the [Methods](https://github.com/ctrezevant/PyEdsby/wiki/Methods) section as well as the comments in the Edsby class itself in order to understand how it all works.

- *NID*: One of several unique identifiers issued to objects by Edsby (assignments, classes, feed items, files, users, etc) and the first of the two main types.

- *RID*: The second of the two types of identifiers. I'm not sure why it's a separate/distinct thing, but it is. 

- *classNID/classID*: The NID of a course. The `getClassIDList` method will return a dict containing the NID, RID, and human readable names of all your courses.
  - *Note:* My district splits courses into semesters, so if you're querying in your second semester of school, you'll also get data for your first semester courses. You'll need to determine which set of IDs corresponds with which.

- *classRID*: The RID of a course.

