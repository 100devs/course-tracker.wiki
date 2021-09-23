## Routes  
Format: "METHOD" "ROUTE" "dESCRIPTION  
```jsx  
@GET /LOGIN   
@DESC LOGIN PAGE  
```  
TO DO:  
- [x] Routes: Move model code blocks to models  
- [ ] Routes: Write new code blocks that show what front-end should CRUD  
### Auth Routes  

GET /admin    

POST /signup  
- Creates a new user  

POST /login  
- Verify existing user  
```jsx  
{  
	email: String,  
	password: String,  
}  
```
## Models  
### User  
```jsx
// Define what data sent will be
{
	email: String [required],
	password: String [required],
	userName: ...,
	profilePic: ...,
	discordName: ... [required],
	twitterName: ...,
	twitchName: ...,
	githubName: ...,
	portfolioSite: ...,
	isAdmin: Boolean,
}
```  
### Task  
```jsx
{
	taskID: String,
	week: Number,
	category: String (video \ daily \ article \ ),
	link: String (optional),
	description: String,
	internalNote: String (optional), // for admin?
	
}

```  
### Week  
```jsx
{
	week: Number,
	userId: { type: ObjectID, ref: User },
	tasks: [ { type: Object, ref: Task } ],
	completed: Boolean,
	
}

Timestamps: true;
```  



## Controllers  

### NPM Packages  

### Middleware  