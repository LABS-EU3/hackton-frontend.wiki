
Always include a message with your commit. The message should be a short description of the task you've completed. We prefer short messages to long.

```
<subject>:
<BLANK LINE>
<body>
<BLANK LINE>
<type>(<scope>)
```

1. Include a short description of what the commit does as ```<subject>``` e.g `style input fields`
2. The trello card the commit is related to as ```<scope>``` e.g `user signup`

2. Use any of the following keywords "Finishes", "Fixes", or "Delivers" to change the state of the story as <type>

## Keywords as ```<type```
"Finishes" for commits related to a particular trello card, 
"Fixes" for bugs,
"Delivers" to deliver a finished Feature for review".

Example:

 ``` 
git commit -m "do the awesome:

body of commit goes here

[(Finishes|Fixes|Delivers) related_trello_card]"
```
Commit messages should be descriptive and written in imperative phrasing.

Imagine that your commit message is prefixed by "If applied this commit will"

Example

"If applied this commit will"

 ```
git commit -m "add user signup functionality:

style form for user signup

[Finishes user sign up]"
```
