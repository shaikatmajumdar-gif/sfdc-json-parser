# SFDC JSON Parser

---

Apex natively supports JSON deserialization, but drilling into deeply nested, untyped JSON payloads quickly turns into a wall of casts to `Map<String, Object>` and `List<Object>`. JSONParse bridges this gap by wrapping every node of a JSON document so you can navigate it with a simple path syntax and extract strongly typed primitive values.

---

## Table of Contents

- [SFDC JSON Parser](#sfdc-json-parser)
  - [Table of Contents](#table-of-contents)
  - [Features](#features)
  - [Overview](#overview)
  - [Getting Started](#getting-started)
    - [Project Structure](#project-structure)
    - [Deployment](#deployment)
    - [Running Tests](#running-tests)
  - [Concepts](#concepts)
  - [Usage](#usage)
  - [References](#references)
    - [What can I pass to get()?](#what-can-i-pass-to-get)
      - [Custom Separator Character Sequence](#custom-separator-character-sequence)
    - [Working with Collections](#working-with-collections)
    - [Dynamic Inspection](#dynamic-inspection)
    - [Primitive Value Extraction](#primitive-value-extraction)
  - [Limitations](#limitations)
  - [Contributing](#contributing)

## Features

* Path-based navigation of nested JSON (`menu.popup.menuitem.[1].name`)
* Mixed key and array index tokens
* Configurable path separator
* Collection wrappers (`asMap()` / `asList()`)
* Dynamic inspection (`isObject()` / `isArray()`)
* Existence checks (`exists()`), with optional not-null assertion
* Typed primitive extraction (Blob, Boolean, Date, Datetime, Decimal, Double, Id, Integer, Long, String, Time)
* Descriptive, typed exceptions

## Overview

If you're sick of writing code like this:

```apex
Map<String, Object> root = (Map<String, Object>)JSON.deserializeUntyped(someJSON);
Map<String, Object> menu = (Map<String, Object>)root.get('menu');
Map<String, Object> popup = (Map<String, Object>)menu.get('popup');
List<Object> menuitem = (List<Object>)menu.get('menuitem');
Map<String, Object> secondItem = (Map<String, Object>)menuitem.get(1);
String thingIActuallyWanted = String.valueOf(secondItem.get('name'));
```

...then this parser is for you! Voila!

```apex
new JSONParse(someJSON).get('menu.popup.menuitem.[1].name').getStringValue();
```

Do I have your attention? Great! Now let's go a little deeper.

## Getting Started

This repository is a Salesforce DX project targeting API version **68.0** (Winter '27).

### Project Structure

```
jsonparse-main
├── config
│   └── project-scratch-def.json
├── force-app
│   └── main
│       └── default
│           └── classes
│               ├── JSONParse.cls
│               ├── JSONParse.cls-meta.xml
│               ├── JSONParseTests.cls
│               └── JSONParseTests.cls-meta.xml
├── manifest
│   └── package.xml
├── jest.config.js
├── jsonparse-main.iml
├── LICENSE
├── package.json
├── README.md
└── sfdx-project.json
```

### Deployment

Authorize an org and deploy the source with the Salesforce CLI:

```bash
sf org login web --alias my-org
sf project deploy start --manifest manifest/package.xml --target-org my-org
```

Or spin up a scratch org first:

```bash
sf org create scratch --definition-file config/project-scratch-def.json --alias jsonparse --set-default
sf project deploy start --source-dir force-app
```

### Running Tests

```bash
sf apex run test --class-names JSONParseTests --result-format human --code-coverage --wait 10
```

## Concepts

The idea of JSONParse is that a JSON payload is treated as a tree, with each node in the tree wrapped in an instance of JSONParse. So you start with a JSONParse instance at the root, and as you drill deeper into the nested data structure you are revealing yet more JSONParse instances.

At any time you can use your current JSONParse instance to get one of two collection types (Maps/Lists), or raw data primitives, depending on what this particular JSONParse node is wrapping (an object, an array, or a primitive).

A little fuzzy? That's OK, let's look at some examples.

## Usage

Let's start with a simple example. Say we have the following JSON structure:

```json
{"menu": {
  "id": "file",
  "value": "File",
  "popup": {
    "menuitem": [
      {"value": "New", "onclick": "CreateNewDoc()"},
      {"value": "Open", "onclick": "OpenDoc()"},
      {"value": "Close", "onclick": "CloseDoc()"}
    ]
  }
}}
```

We always start by instantiating JSONParse with a String value that holds some JSON:

```apex
JSONParse root = new JSONParse(someJSONData);
```

If we wanted to get to the `value` property inside `menu`, we would do this:

```apex
root.get('menu.value').getStringValue(); // "File"
```

But what is actually happening here? Let's be a little more verbose:

```apex
JSONParse childNode = root.get('menu.value');
childNode.getStringValue(); // "File"
```

The `get()` method is our key workhorse method in JSONParse. It allows us to drill into the tree structure and always returns an instance of JSONParse.

For additional clarity:

```apex
System.debug(root.toStringPretty());
```
```json
{
  "menu" : {
    "popup" : {
      "menuitem" : [ {
        "onclick" : "CreateNewDoc()",
        "value" : "New"
      }, {
        "onclick" : "OpenDoc()",
        "value" : "Open"
      }, {
        "onclick" : "CloseDoc()",
        "value" : "Close"
      } ]
    },
    "value" : "File",
    "id" : "file"
  }
}
```

```apex
System.debug(root.get('menu.popup').toStringPretty());
```
```json
{
  "menuitem" : [ {
    "onclick" : "CreateNewDoc()",
    "value" : "New"
  }, {
    "onclick" : "OpenDoc()",
    "value" : "Open"
  }, {
    "onclick" : "CloseDoc()",
    "value" : "Close"
  } ]
}
```

```apex
System.debug(root.get('menu.popup.menuitem').toStringPretty());
```
```json
[ {
  "onclick" : "CreateNewDoc()",
  "value" : "New"
}, {
  "onclick" : "OpenDoc()",
  "value" : "Open"
}, {
  "onclick" : "CloseDoc()",
  "value" : "Close"
} ]
```

```apex
System.debug(root.get('menu.popup.menuitem.[0]').toStringPretty());
```
```json
{
  "onclick" : "CreateNewDoc()",
  "value" : "New"
}
```

You can see as we drill deeper and deeper into the data structure, we get smaller and smaller slices of the tree back.

Don't be misled by these examples that all start from `root`. You can just as easily drill partway down, do some stuff, then keep going. You can even do things like this:

```apex
root.get('menu.popup').get('menuitem').get('[2].onclick').getStringValue();
```

## References

### What can I pass to get()?
```apex
public JSONParse get(String path) {}
```

The syntax for what you pass to the `get()` method is simple. You are passing a series of tokens separated by periods. A token is either:

1. An array token
2. A key token

Array tokens look like this: \[2]

They are used to choose a specific item in an array.

The other token type, key tokens, are just simple strings that are going to be used to match on a JSON object property name. This matching is **case sensitive**.

You can mix and match these two token types to your heart's content. Just remember you are following your JSON data structure, so your get() path that you send should match it!

Tokens are always separated by a period. Here's a common mistake (don't do this):

```apex
// NOT VALID SYNTAX
root.get('menu.popup.menuitem[0]');

// VALID SYNTAX
root.get('menu.popup.menuitem.[0]');
```

#### Custom Separator Character Sequence

If for some reason a dot does not work as a separator for you (perhaps you have property names with dots in them), you can override the separator character at runtime.

```apex
JSONParse.SEPARATOR = ';';
root.get('menu;popup');
```

### Working with Collections

If you'd like to work with your collection nodes (object = Map, array = List), there are two methods on JSONParse:

```apex
public Map<String, JSONParse> asMap() {}
public List<JSONParse> asList() {}
```

So, to build on our previous examples, you could do something like this:

```apex
for(JSONParse node : root.get('menu.popup.menuitem').asList()) {

    System.debug('Onclick: ' + node.get('onclick').getStringValue());
}
```

Or this:

```apex
Map<String, JSONParse> menuProperties = root.get('menu').asMap();

System.debug(menuProperties.keySet()); // (id, value, popup)

for(String key : menuProperties.keySet()) {

  JSONParse node = menuProperties.get(key);
}
```

You can of course nest and repeat these patterns, to drill into arbitrarily complex data structures.

### Dynamic Inspection

There's some discovery built into the parser so you can explore the JSON structure without knowing the shape in advance.

To do so, simply combine the two collection methods you just saw with these utility methods:

```apex
public Boolean isObject() {}
public Boolean isArray() {}
```

These two methods peek under the covers at the wrapped data and give you some information about what's inside. Here's an arbitrary example, where I use recursion to perform a dynamic inspection of the entire JSON tree. Obviously this is contrived but it should give you an idea of what's possible!

You can copy this entire snippet into Anonymous Apex and run it yourself.

**Anonymous Apex Snippet**
```apex
public void explore(JSONParse node, Integer depth) {

    if(!(node.isObject() || node.isArray())) {
        System.debug( '*'.repeat(depth) + node.getValue());
    }
	
    if(node.isObject()) {
        for(String key : node.asMap().keySet()) {
            explore(node.get(key), depth + 1);
        }
    }
	
    if(node.isArray()) {
        for(JSONParse item : node.asList()) {
            explore(item, depth + 1);
        }
    }
}

JSONParse root = new JSONParse('{"menu":{"id":"file","value":"File","popup":{"menuitem":[{"value":"New","onclick":"CreateNewDoc()"},{"value":"Open","onclick":"OpenDoc()"},{"value":"Close","onclick":"CloseDoc()"}]}}}');

explore(root, 0);
```

**Result**
```
13:37:23.34 (39921697)|USER_DEBUG|[3]|DEBUG|**file
13:37:23.34 (40158891)|USER_DEBUG|[3]|DEBUG|**File
13:37:23.34 (40964502)|USER_DEBUG|[3]|DEBUG|*****New
13:37:23.34 (41091905)|USER_DEBUG|[3]|DEBUG|*****CreateNewDoc()
13:37:23.34 (41310876)|USER_DEBUG|[3]|DEBUG|*****Open
13:37:23.34 (41477025)|USER_DEBUG|[3]|DEBUG|*****OpenDoc()
13:37:23.34 (41820815)|USER_DEBUG|[3]|DEBUG|*****Close
13:37:23.34 (41952080)|USER_DEBUG|[3]|DEBUG|*****CloseDoc()
```

### Primitive Value Extraction

A parser is no good if you can't get to the juicy stuff it's wrapped around!

There are a number of methods to pull primitive values out of JSONParse nodes. In general we followed the conventions in the native JSONParser class, except in a few places where we supported a broader / more flexible set of behaviors. For example, you can build Date or Time instances from Long values.

```
public Blob getBlobValue() {}

public Boolean getBooleanValue() {}

public Datetime getDatetimeValue() {}

public Date getDateValue() {}

public Decimal getDecimalValue() {}

public Double getDoubleValue() {}

public Id getIdValue() {}

public Integer getIntegerValue() {}

public Long getLongValue() {}

public String getStringValue() {}

public Time getTimeValue() {}

public Object getValue() {}
```

## Limitations

This helper class only reads JSON, it does not write it. For writing, may we suggest using the native and perfectly serviceable [JSON.serialize()](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_class_System_Json.htm)!

## Contributing

Issues and pull requests are welcome. Please make sure `JSONParseTests` passes and keeps full coverage of `JSONParse` before you submit a change.
