## Table of Contents
1. [Get Notes](#getnotes)
2. [Generate URL Notes](#generatenotes)
3. [Add Markdown Notes](#addnotes)
4. [Delete Notes](#deletenotes)
5. [Modify Notes](#modifynotes)
6. [View Notes](#666)
7. [Add tag](#777)
8. [Check Archived Notes (Classification)](#888)
9. [Search Notes](#999)

<h2 id="getnotes">Get Notes</h2>

#### Target URL
```
serverURL:serverPort/api/allNotes
```
#### Request
Method: ```GET```
#### Fields
| Global Element| Description| Type|
| ------------ | ------------ | ------------ |
|user_name   |User who owns the note   | String  |
|title   | Title of the note  | String  |
|content   | Content of the note  | String  |
|tag   | Tag of the note  | Array  |
|date   | Date when note is saved  | Date  |
|sourceLink   | URL where the note is generated from  | String  |
|id   | ID of the note  |ObjectId  |
#### Response
```Status Code: 500, 401, 200```
<br>If an error occurs in the database process, return error code 500.
<br>If an unauthorized user is detected,  return code 401.
<br>If getting info successfully, return code 200.
#### Response Example
##### **Code:** 500 Bad Request
##### **Content:**
```
{
    "message": "Note tag is empty."
}
```
##### **Code:** 401 User Not Found
##### **Content:**
```
{
    "message": "Unauthorized user."
}
```
##### **Code:** 200 OK
##### **Content:**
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
"id": "ObjectId"
}
```

<h2 id="generatenotes">Generate URL Notes</h2>

#### Target URL
```
serverURL:serverPort/api/generateNote
```
#### Request
Method: ```POST```
#### Fields
| Global Element| Description| Type|
| ------------ | ------------ | ------------ |
|user_name   |User who owns the note   | String  |
|title   | Title of the note  | String  |
|content   | Content of the note  | String  |
|tag   | Tag of the note  | Array  |
|date   | Date when note is saved  | Date  |
|sourceLink   | URL where the note is generated from  | String  |
|id   | ID of the note  |ObjectId  |
#### Response
```Status Code: 500, 401, 200```
<br>If an error occurs in the database process, return error code 500.
<br>If an unauthorized user is detected, return code 401.
<br>If getting info successfully, return code 200.
#### Response Example
##### **Code:** 500 Bad Request
##### **Content:**
```
{
    "message": "Note tag is empty."
}
```
##### **Code:** 401 User Not Found
##### **Content:**
```
{
    "message": "Unauthorized user."
}
```
##### **Code:** 200 OK
##### **Content:**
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
"id": "ObjectId"
}
```

<h2 id="addnotes">Add Markdown Notes</h2>

#### Target URL
```
serverURL:serverPort/api/addNote
```
#### Request
Method: ```POST```
#### Fields
| Global Element| Description| Type|
| ------------ | ------------ | ------------ |
|user_name   |User who owns the note   | String  |
|title   | Title of the note  | String  |
|content   | Content of the note  | String  |
|tag   | Tag of the note  | Array  |
|date   | Date when note saved  | Date  |
|id   | ID of the note  |ObjectId  |
#### Response
```Status Code: 500, 401, 200```
<br>If an error occurs in the database process, return error code 500.
<br>If an unauthorized user is detected, return code 401.
<br>If getting info successfully, return code 200.
#### Response Example
##### **Code:** 500 Bad Request
##### **Content:**
```
{
    "message": "Note tag is empty."
}
```
##### **Code:** 401 User Not Found
##### **Content:**
```
{
    "message": "Unauthorized user."
}
```
##### **Code:** 200 OK
##### **Content:**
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
"id": "ObjectId"
}
```

<h2 id="deletenotes">Delete Notes</h2>

#### Target URL
```
serverURL:serverPort/api/deleteNote
```
#### Request
Method: ```POST```
##### Fields
| Global Element| Description| Type|
| ------------ | ------------ | ------------ |
|user_name   |User who owns the note   | String  |
|id   | ID of the note  |ObjectId  |
#### Response
```Status Code: 500, 401, 200```
<br>If an error occurs in the database process, return error code 500.
<br>If an unauthorized user is detected, return code 401.
<br>If getting info successfully, return code 200.
#### Response Example
##### **Code:** 500 Bad Request
##### **Content:**
```
{
    "message": "Note ID is empty."
}
```
##### **Code:** 401 User Not Found
##### **Content:**
```
{
    "message": "Unauthorized user."
}
```
##### **Code:** 200 OK
##### **Content:**
```
{
	"username": "software",
	"id": "ObjectId("5a010228a61a9116f300fa08")"
}
```

<h2 id="modifynotes">Modify Notes</h2>

#### Target URL
```
serverURL:serverPort/api/modify
```
#### Request
Method: ```POST```
#### Fields
| Global Element| Description| Type|
| ------------ | ------------ | ------------ |
|user_name   |User who owns the note   | String  |
|title   | Title of the note  | String  |
|content   | Content of the note  | String  |
|tag   | Tag of the note  | Array  |
|date   | Date when note is saved  | Date  |
|sourceLink   | URL where the note is generated from  | String  |
|id   | ID of the note  |ObjectId  |
#### Response
```Status Code: 500, 401, 200```
<br>If an error occurs in the database process, return error code 500.
<br>If an unauthorized user is detected, return code 401.
<br>If getting info successfully, return code 200.
#### Response Example
##### **Code:** 500 Bad Request
##### **Content:**
```
{
    "message": "Note tag is empty."
}
```
##### **Code:** 401 User Not Found
##### **Content:**
```
{
    "message": "Unauthorized user."
}
```
##### **Code:** 200 OK
##### **Content:**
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
"id": "ObjectId"
}
```

<h2 id="666">View Notes</h2>

#### Target URL
```
serverURL:serverPort/api/viewnote
```
#### Request
Method: ```GET```
#### Fields
| Global Element| Description| Type|
| ------------ | ------------ | ------------ |
|user_name   |User who owns the note   | String  |
|title   | Title of the note  | String  |
|content   | Content of the note  | String  |
|tag   | Tag of the note  | Array  |
|date   | Date when note is saved  | Date  |
|sourceLink   | URL where the note is generated from  | String  |
|id   | ID of the note  |ObjectId  |
#### Response
```Status Code: 500, 401, 200```
<br>If an error occurs in the database process, return error code 500.
<br>If an unauthorized user is detected, return code 401.
<br>If getting info successfully, return code 200.
#### Response Example
##### **Code:** 500 Bad Request
##### **Content:**
```
{
    "message": "Note ID is empty."
}
```
##### **Code:** 401 User Not Found
##### **Content:**
```
{
    "message": "Unauthorized user."
}
```
##### **Code:** 200 OK
##### **Content:**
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
"id": "ObjectId"
}
```

<h2 id="777">Add Tag</h2>

#### Target URL
```
serverURL:serverPort/api/addtag
```
#### Request
Method: ```POST```
#### Fields
| Global Element| Description| Type|
| ------------ | ------------ | ------------ |
|user_name   |User who owns the note   | String  |
|tag   | Tag of the note  | Array  |
#### Response
```Status Code: 500, 401, 200```
<br>If an error occurs in the database process, return error code 500.
<br>If an unauthorized user is detected, return code 401.
<br>If getting info successfully, return code 200.
#### Response Example
##### **Code:** 500 Bad Request
##### **Content:**
```
{
    "message": "Note tag is empty."
}
```
##### **Code:** 401 User Not Found
##### **Content:**
```
{
    "message": "Unauthorized user."
}
```
##### **Code:** 200 OK
##### **Content:**
```
{
"user_name":"software",
"tag": [
			{
			"user_name":"software",
			"name":"angular"
			}
		 ],
}
```

<h2 id="888">Check Archived Notes (Classification)</h2>

#### Target URL
```
serverURL:serverPort/api/archive
```
#### Request
Method: ```POST```
#### Fields
| Global Element| Description| Type|
| ------------ | ------------ | ------------ |
|user_name   |User who owns the note   | String  |
|title   | Title of the note  | String  |
|content   | Content of the note  | String  |
|tag   | Tag of the note  | Array  |
|date   | Date when note is saved  | Date  |
|sourceLink   | URL where the note is generated from  | String  |
|id   | ID of the note  |ObjectId  |
#### Response
```Status Code: 500, 401, 200```
<br>If an error occurs in the database process, return error code 500.
<br>If an unauthorized user is detected, return code 401.
<br>If getting info successfully, return code 200.
#### Response Example
##### **Code:** 500 Bad Request
##### **Content:**
```
{
    "message": "Note tag is empty."
}
```
##### **Code:** 401 User Not Found
##### **Content:**
```
{
    "message": "Unauthorized user."
}
```
##### **Code:** 200 OK
##### **Content:**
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
"id": "ObjectId"
}
```

<h2 id="999">Search Notes</h2>

#### Target URL
```
serverURL:serverPort/api/search
```
#### Request
Method: ```POST```
#### Fields
| Global Element| Description| Type|
| ------------ | ------------ | ------------ |
|user_name   |User who owns the note   | String  |
|title   | Title of the note  | String  |
|content   | Content of the note  | String  |
|tag   | Tag of the note  | Array  |
|date   | Date when note is saved  | Date  |
|sourceLink   | URL where the note is generated from  | String  |
|id   | ID of the note  |ObjectId  |
#### Response
```Status Code: 500, 401, 200```
<br>If an error occurs in the database process, return error code 500.
<br>If an unauthorized user is detected, return code 401.
<br>If getting info successfully, return code 200.
#### Response Example
##### **Code:** 500 Bad Request
##### **Content:**
```
{
    "message": "Note tag is empty."
}
```
##### **Code:** 401 User Not Found
##### **Content:**
```
{
    "message": "Unauthorized user."
}
```
##### **Code:** 200 OK
##### **Content:**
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
"id": "ObjectId"
}
```