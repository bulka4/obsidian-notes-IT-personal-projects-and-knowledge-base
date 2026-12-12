Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
To add properties to an object, we can use the following syntax:
```javascript
const task = { id: 1, title: "Learn React" };
const status = "completed"
// below command will create a new object with all the properties of the `task` object plus a new "status" property
{
	...task,
    status: status
}

// shorter version for the same change:
{...task, status}
```
