## All the Important Lesson Learned && Findings with JavaScript Obejcts

### 1. The property of an object can be another object
While doing the _TreeHouse_ training on OOJS found out that you can link objects together. The property of one object can be pointed to another object. 
```js
const rex = new Pet('dog', 2, "dobberman", "woof");
rex.owner = new Owner("John", "1234 Main St.");
rex.owner.phoneNumber = "517-999-8766";
```

