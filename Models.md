#### Users
```javascript
var UserSchema = new Schema({
	username: {
		type: String,
		unique: true,
		require: true,
		trim: true,
		validate: [validateUserName, 'Username must be 3-32 characters']
	},
	email: {
		type: String,
		unique: true,
		match: [emailRegex, 'Please enter a valid email'],
		validate: [validateUniqueEmail, 'E-mail address is already in-use']
	},
	hashed_password: {
		type: String,
		require: true,
		validate: [validatePassword, 'Password cannot be blank']
	},
	firstname: {
		type: String
	},
	lastname: {
		type: String
	},
	birthday: {
		type: Date
	},
	avatar: {
		type: String,
		default: 'son.png'
	},
	role: {
		type: String
	},
	createdDate: {
		type: Date,
		default: Date.now
	},
	status: String,
	salt: String
}, {
	collection: 'users'
});
```

#### Task

```javascript
var TaskSchema = new Schema({
	_userId: {
		required: true,
		type: Schema.Types.ObjectId,
		ref: 'Users'
	},

	isCompleted: {
		type: Boolean,
		default: false
	},

	date: String,

	content: String,

	createdDate: {
		type: Date,
		default: Date.now
	},

	estimation: Number
}, {
	collection: 'tasks'
});
```

#### Projects

```javascript
var ProjectSchema = new Schema({
	name: {
		type: String,
		require: true,
		trim: true
	},

	scrumMaster: {
		type: Schema.Types.ObjectId,
		ref: 'Users'
	},

	createdDate: {
		type: Date,
		default: Date.now
	}
});
```

#### UserProject

```javascript
var UserProjectSchema = new Schema({

	_project: {
		type: Schema.Types.ObjectId,
		ref: 'Projects'
	},

	_user: {
		type: Schema.Types.ObjectId,
		ref: 'Users'
	},

	createdDate: {
		type: Date,
		default: Date.now
	}
});
```