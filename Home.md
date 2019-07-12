Hi!

This is documentation for json-sl. In order to understand json-sl, you should probably understand JSON first. 

### Learn [JSON](https://json.org) in 2 Minutes
If you know all of these rules, you know JSON.
* JSON is a data-storage format. 
* A valid JSON document is exactly one JSON `value`.

**Value**: any of these things:
* **Object**: 0 or more `properties` between `{` and `}` separated by `,`
* * **Property**: A `name` followed by `:` followed by a `value`. Properties **only** exist inside of `objects`.
```
{
    "foo": false,
    "bar": true
}
```
* * * **Name**: A `string` representing the name of this property.
* **Array**: 0 or more `values` between `[` and `]` separated by `,`
* **String**: `"` followed by 0 or more of any character except `"` followed by `"`.
* * _Tip_: See [json.org](https://json.org/)- you can include `"` and other special characters in your `string` by using a backslash, ie: 
```
{
    "The \"so-called\" name": "Spider-Man",
    "Leading Theory": "Peter Parker"
}
```
* **Number**: A number like `0` or `45000` or `-0.34` or `-32.5e-8` See https://json.org for more information.
* **true**: Literally, the word `true`
* **false**: Literally, the word `false`
* **null**: Literally, the word `null`

Here is some JSON you might find in a top-secret intelligence agency's database:
```
{
  "name": "Fred",
  "main hand": {
    "name": "pencil",
    "led remaining": 0.5,
    "is deadly": true
  },
  "other hand": null,
  "is ready": false,
  "flagged for home invasion": true,
  "armpits sniffed": [
    "Fred", "Gilbert", "Jessica", "Velma"
  ],
  "cash": 450
}
```
That's it, now you're ready to start using JSON, and learning json-sl :)

## Part 1
json-sl is a scripting language for json. It's very young, and the features aren't really in stone yet. However, if you're planning on processing JSON in your app, you may be interested in how json-sl handles this problem.

### Understanding json-sl
json-sl has a name parser and a value parser. They are very similar in terms of syntax, but serve different purposes. Let's look at some JSON:
```JSON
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

### How to perform maths in json-sl

That's great data and all, and we can process that data to place this developer on the right job. There's a problem though, we have to process all of this data for all of the developers to figure out who is best fit for the "Web Developer" position.

Well, json-sl has math, so we could simply add this field:
```JSON
"web_developer": "(javascript + html +  nodejs + php + css) / 5"
```
We're setting a property, `web_developer`, to an equation here. The equation represents the average of the developer's skills. As you can see, we get the average by adding the skills together and dividing them by `5` (because there are 5 skills.)

So our json-sl would look like this:
```JSON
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
```JSON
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
As you can see, json-sl parses the equation to produce JSON that's ready to be used in our app. Our app doesn't need to know the equation used to create the `web_developer` average. On the other hand, our app has access to the json-sl version.

### Strings
In the json-sl input you may or may not have noticed, but the `name` field was changed from "Paul" to ".Paul", and then json-sl removed the `.` in the output. What's going on here?

The `.` operator (when in the very front of strings) is used to signal off the value parser for this line, and return a string instead. For now it works as a good way to return a string like "Paul".

## Part 2
So great, json-sl was able to provide a score for a web developer. The problem now is, that score isn't really relevant. See, some projects focus on PHP full-stack developers, where other projects require Node.js devs. What now?

## How to use conditional properties in json-sl
Conditional properties allow us to use the name parser in json-sl to set properties (or not) based on conditions we set. We can use conditional properties to solve the problem above. It's possible to put a conditional right in Paul's skills object, but we'll end up moving the logic out of the developer later.

Now we're going to need a flag to know if we're concerned with PHP or Node.js. We'll use 0 to represent PHP, and 1 for Node.js. We'll just set it to `rand(0,1)` for now.
```JSON
  "type": "rand(0,1)"
```
Once we have that, we can use conditions to determine when to set properties.
```JSON
  "full_stack if type is 0": "(javascript + html + php + css) / 4",
  "full_stack if type is 1": "(javascript + html + nodejs + css) / 4"
```
Here's what it would look like in full up to this point:
```JSON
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
The output for the above script, if `type` were 0:
```JSON
{
  "name": ".Paul",
  "skills": {
    "type": "0",
    "javascript": 32,
    "html": 51,
    "nodejs": 45,
    "php": 25,
    "css": 84,
    "full_stack": 48
  }
}
```

The problem with the above code, is that the calculations are tied to the developer. Once we build "Paul", his "full_stack" experience is a static number. If we used that code, we'd have to rebuild the developer database often. We don't want to do that. The usefulness of json-sl starts when we run calculations on input data.

To remedy that, let's separate concerns.

## How to work with input in json-sl
The application running json-sl could run in a loop or something with several chunks of data each interacting with json-sl separately. The application then reads in this json-sl script, and replaces the "input" field (below) with real data. Our psuedo-dev may work as a specification which the parent application can use as a clue to the type of data expected by our script.

Here's an example of using Node.js with json-sl and the `fullStack.json` file we're creating in this tutorial. _The function `magicDevLocator()` is not a real function. :(_
```JavaScript
// Require jsonSL:
const jsonSL = require('json-sl');

// Grab our json-sl file:
let fullStack = require('fullStack.json');

// Grab a dev
let dev = magicDevLocator();

// Replace our json-sl input with the dev
fullStack.input = dev;

// Prosper
let result = jsonSL(fullStack);
```
We'll assume that our script is going to run on several different _devs_, so let's design it so we can take a _dev_ as input. 
```JSON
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
Great. Paul is our psuedo-dev. Our mother-script is able to give us Devs just like Paul now. 

We're going to need that `type` field we took out of Paul's data.
```JSON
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
```JSON
  ...
  "type": "rand(0,1)",
  "skills": "input.skills"
```
Now to place that conditional we took out of Paul's data earlier:
```JSON
  ...
  "skills": "input.skills",
  "dev_experience if type is 0": "(skills.javascript + skills.html + skills.php + skills.css) / 4",
  "dev_experience if type is 1":"(skills.javascript + skills.html + skills.nodejs + skills.css) / 4"
}
```

We should also include a String telling us if the test was for PHP or Node.js. We do have 0 and 1, and we can just try and remember that. Strings are more clear, though.
```JSON
  ...
  "job if type is 0": ".PHP",
  "job if type is 1": ".Node.js"
```
The entire script up to this point:
```JSON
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
  "type": "rand(0,1)",
  "skills": "input.skills",
  "dev_experience if type is 0": "(skills.javascript + skills.html + skills.php + skills.css) / 4",
  "dev_experience if type is 1":"(skills.javascript + skills.html + skills.nodejs + skills.css) / 4",
  "job if type is 0": ".PHP",
  "job if type is 1": ".Node.js"
}
```
The output is based on `type`. For 0, the result is:
```JSON
{
  "input": {
    "name": ".Paul",
    "skills": {
      "javascript": 32,
      "html": 51,
      "nodejs": 45,
      "php": 25,
      "css": 84,
    }
  },
  "type": "0",
  "skills": {
      "javascript": 32,
      "html": 51,
      "nodejs": 45,
      "php": 25,
      "css": 84
    },
  "dev_experience": 48,
  "job": ".PHP"
}
```

## How to Control Output in json-sl
In json-sl, if an object has a `value` property, the rest of the object is forgotten, and the value is returned instead. We can use that to limit our output to exactly what we want.

Our above script works fine, but the output is too verbose. Let's use `value` to make our output smaller.
```JSON
  "value": {
    "job": "parent.job",
    "name": "parent.input.name",
    "experience": "parent.dev_experience"
  }
```

Now, our entire script looks like:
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
  "type": "rand(0,1)",
  "skills": "input.skills",
  "dev_experience if type is 0": "(skills.javascript + skills.html + skills.php + skills.css) / 4",
  "dev_experience if type is 1":"(skills.javascript + skills.html + skills.nodejs + skills.css) / 4",
  "job if type is 0": ".PHP",
  "job if type is 1": ".Node.js",
  "value": {
    "job": "parent.job",
    "name": "parent.input.name",
    "experience": "parent.dev_experience"
  }
}
```
The output looks much better now,
```JSON
{
  "job": "PHP",
  "name": "Paul",
  "experience": 48
}
```
or
```JSON
{
  "job": "Node.js",
  "name": "Paul",
  "experience": 53
}
```
