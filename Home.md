Hi!

This is documentation for json-sl. 

json-sl is a scripting language for json. It's very young, and the features aren't really in stone yet. However, if you're planning on processing JSON in your app, you may be interested in how json-sl handles this problem.

# Understanding json-sl
json-sl has a name parser and a value parser. They are very similar in terms of syntax, but serve different purposes. Let's look at some JSON:
```
  {
    "name": "Paul",
    "skills": {
      "javascript": 32,
      "html": 51,
      "nodejs": 25,
      "php": 32,
      "css": 84
    }
  }
```
Here we have an object representing a web developer. A developer has a name and a set of 5 skills (in this example).

## How to perform maths in json-sl

That's great data and all, and we can process that data to place this developer on the right job. There's a problem though, we have to process all of this data for all of the developers to figure out who is best fit for the "Web Developer" position.

Well, json-sl has math, so we could simply add this field:
```
"web_developer": "(javascript + html +  nodejs + php + css) / 5"
```

So our json-sl would look like this:
```
  {
    "name": ".Paul",
    "skills": {
      "javascript": 32,
      "html": 51,
      "nodejs": 25,
      "php": 32,
      "css": 84,
      "web_developer": "(javascript + html +  nodejs + php + css) / 5"
    }
  }
```
json-sl output:
```
  {
    "name": "Paul",
    "skills": {
      "javascript": 32,
      "html": 51,
      "nodejs": 25,
      "php": 32,
      "css": 84,
      "web_developer": 44.8
    }
  }
```

In the json-sl input you may or may not have noticed, but the `name` field was changed from "Paul" to ".Paul", and then json-sl removed the `.` in the output. What's going on here?

The `.` operator (when in the very front of strings) is used to signal off the value parser for this line, and return a string instead. For now it works as a good way to return a string like "Paul".

So great, json-sl was able to provide a score for a web developer. The problem now is, that score isn't really relevant. See, some projects focus on PHP full-stack developers, where other projects require Node.js devs. What now?

## How to use conditional properties in json-sl
Conditional properties allow us to use the name parser in json-sl to set properties (or not) based on conditions we set. We can use conditional properties to solve the problem above. It's possible to put a conditional right in Paul's skills object, but we'll end up moving the logic out of the developer later.
```
{
  "name": ".Paul",
  "skills": {
    "type": "rand(0,1)",
    "javascript": 32,
    "html": 51,
    "nodejs": 45,
    "php": 25,
    "css": 84,
    "full_stack if type is 0": "(javascript + html + php + css) / 4",
    "full_stack if type is 1": "(javascript + html + nodejs + css) / 4"
  }
}
```


To solve that, let's separate concerns. We'll assume that our script is going to run on several different devs, so let's design it so we can take a dev as input. 
```
{
  "input": {
    "name": ".Paul",
    "skills": {
      "javascript": 32,
      "html": 51,
      "nodejs": 45,
      "php": 25,
      "css": 84
    }
  }
}
```
Great. Now we're going to need a flag to know if we're concerned with PHP or Node.js. We'll use 0 to represent PHP, and 1 for Node.js. We'll just set it to `rand(0,1)` for now.
```
{
  "input": {
    "name": ".Paul",
    "skills": {
      "javascript": 32,
      "html": 51,
      "nodejs": 45,
      "php": 25,
      "css": 84
    }
  },
  "type": "rand(0,1)"
}
```
Now we want to evaluate Paul's skills based on the type of job. Before we do that, though, let's use a **reference** so we don't have to type as much. We'll just reference "skills".
```
  ...
  "type": "rand(0,1)",
  "skills": "input.skills"
```
Now for the conditional,
```
  ...
  "skills": "input.skills",
  "dev_experience if type is 0": "(skills.javascript + skills.html + skills.php + skills.css) / 4",
  "dev_experience if type is 1":"(skills.javascript + skills.html + skills.nodejs + skills.css) / 4"
}
```