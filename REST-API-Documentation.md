## Table of Contents
1. [Get Notes](#getnotes)
2. [Generate Notes](#generatenotes)
3. [Add Notes](#addnotes)
4. [Delete Notes](#deletenotes)
5. [Modify Notes](#modifynotes)


<h2 id="getnotes">Get Notes</h2>

##### Target URL
```
serverURL:serverPort/api/allNotes
```

#### Request

Method: ```GET```

##### Fields
| Global Element| Description| Type|
| ------------ | ------------ | ------------ |
|user_name   |The User who writes the note   | String  |
|title   | The title of the note  | String  |
|content   | The content of the note  | String  |
|tag   | The tag of the note  | Array  |
|date   | The date when note saved  | Date  |
|sourceLink   | The URL where the note generates from  | String  |
|id   | The id of the note  |ObjectId  |

#### Response
```Status Code: 500, 401, 200```
<br>If an error occurs in the database process, return a 500 error code.
If an unauthorized user detected,  return a 401 code.
If getting info sucessfully, return a 200 code.
##### Response Example
```
{
"title": ""How To Start a Blog in 2017",
"content":"This is content!!!",
"date":"2017-11-07T00:43:21.919Z",
"sourceLink":"https://www.bloggingbasics101.com/how-do-i-start-a-blog/",
"user_name":"software",
"tag": [
			{
			"user_name":"software",
			"name":"angular"
			}
		 ],
"_id": "ObjectId"
}
```

<h2 id="generatenotes">Generate Notes</h2>

#### Target URL
```
serverURL:serverPort/api/generateNote
```
#### Request
Method: ```POST```
##### Example
```
{
"user_name":"software",
"title": ""How To Start a Blog in 2017",
"content":"This is content!!!"
}
```
##### Fields
| Global Element| Description| Type|
| ------------ | ------------ | ------------ |
|user_name   |The User who writes the note   | String  |
|title   | The title of the note  | String  |
|content   | The content of the note  | String  |
#### Response
```Status Code: 401, 200```
<br>If an unauthorized user detected,  return a 401 code.
If getting info sucessfully, return a 200 code.

<h2 id="addnotes">Add Notes</h2>

#### Target URL
```
serverURL:serverPort/api/addNote
```
#### Request
Method: ```POST```
##### Example
```
{
"title": "How To Start a Blog in 2017",
"content":"This is content!!!"
"date":"2017-11-07T00:43:21.919Z",
"sourceLink":"https://www.bloggingbasics101.com/how-do-i-start-a-blog/",
"user_name":"software",
"tag": [
			{
			"user_name":"software",
			"name":"angular"
			}
		 ],
"_id": "ObjectId"
}
```
##### Fields
| Global Element| Description| Type|
| ------------ | ------------ | ------------ |
|user_name   |The User who writes the note   | String  |
|title   | The title of the note  | String  |
|content   | The content of the note  | String  |
|tag   | The tag of the note  | Array  |
|date   | The date when note saved  | Date  |
|sourceLink   | The URL where the note generates from  | String  |
|id   | The id of the note  |ObjectId  |
#### Response
```Status Code: 500, 401, 200```
<br>If an error occurs in the database process, return a 500 error code.
If an unauthorized user detected,  return a 401 code.
If getting info sucessfully, return a 200 code.

<h2 id="deletenotes">Delete Notes</h2>

#### Target URL
```
serverURL:serverPort/api/deleteNote
```
#### Request

Method: ```POST```

##### Example
```
{
	"username": "software",
	"_id": "ObjectId("5a010228a61a9116f300fa08")"
}
```
##### Fields
| Global Element| Description| Type|
| ------------ | ------------ | ------------ |
|user_name   |The User who writes the note   | String  |
|id   | The id of the note  |ObjectId  |
#### Response
```Status Code: 500, 401, 200```
<br>If an error occurs in the database process, return a 500 error code.
If an unauthorized user detected,  return a 401 code.
If getting info sucessfully, return a 200 code.

<h2 id="modifynotes">Modify Notes</h2>

#### Target URL
```
serverURL:serverPort/api/modify
```
#### Request

Method: ```POST```
##### Fields
| Global Element| Description| Type|
| ------------ | ------------ | ------------ |
|user_name   |The User who writes the note   | String  |
|title   | The title of the note  | String  |
|content   | The content of the note  | String  |
|tag   | The tag of the note  | Array  |
|date   | The date when note saved  | Date  |
|sourceLink   | The URL where the note generates from  | String  |
|id   | The id of the note  |ObjectId  |
#### Response
```Status Code: 401, 200```
<br>If an unauthorized user detected,  return a 401 code.
If getting info sucessfully, return a 200 code.