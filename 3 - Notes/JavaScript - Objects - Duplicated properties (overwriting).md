Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
In JavaScript, when an object contains the same property more than once, the last value wins.

For example, when we add a property that already exists and overwrite it like this:
```javascript
const task = { id: 1, title: "Learn React", status: "todo" };
const status = "completed"
// below command will change the "status" property of the "task" object
// into "completed"
{
	...task,
    status: status
}

// shorter version for the same change:
{...task, status}
```
