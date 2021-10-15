The point of this style guide, while short, is to attempt and enforce code consistency and improve readability. Most of of the style issues are solved by `eslint` and `tslint` rules which throw either errors or warnings when a rule has been violated. There are a few unique code styles borrowed from other popular style guides or unique to the repo based on recurring readability issues. For everything else, you should use Prettier.

## Prettier

<a name="prettier--general"></a><a name="1.1"></a>
[1.1](#prettier--general) The project includes a configuration file for the Prettier package that ensures that code is more or less in the same formatting style. Configure your IDE to run prettier on document save.


## Imports
<a name="imports--ordering"></a><a name="2.1"></a>
[2.1](#imports--ordering) Group and order imports statements using the following criteria

1. First-party dependencies
    -  Dependencies part of the "batteries included" package from framework such as `@angular`, `@nest`, etc
1. Third-party dependencies
    - Any public NPM libraries that are installed separately such as `chart.js`
1. Monorepo libraries
    - Any internal monorepo library that is prefixed by `@tamu-gisc`
1. Relative imports
    - Imports relative to a monorepo library that use relative path imports, such as `../../../some/path.ts`
1. Typings imports
     - Typings such as `esri`, `mapbox-gl`

There must be a blank line between adjacent groups.

Example:

```js
// bad
import { Component, OnInit, OnDestroy } from '@angular/core';
import { loadModules } from 'esri-loader';
import esri = __esri;
import { Subject, ReplaySubject } from 'rxjs';
import { ResponsiveService } from '@tamu-gisc/dev-tools/responsive';
import { Connections } from '../../environments/environment';
import { MapServiceInstance, MapConfig } from '@tamu-gisc/maps/esri';
import { SomeComponent } from '../../../../components/some-component/component';
import { takeUntil } from 'rxjs/operators';


// good
import { Component, OnInit, OnDestroy } from '@angular/core';
import { Subject, ReplaySubject } from 'rxjs';
import { takeUntil } from 'rxjs/operators';

import { loadModules } from 'esri-loader';

import { MapServiceInstance, MapConfig } from '@tamu-gisc/maps/esri';
import { ResponsiveService } from '@tamu-gisc/dev-tools/responsive';

import { Connections } from '../../environments/environment';
import { SomeComponent } from '../../../../components/some-component/component';

import esri = __esri;
```

<a name="imports--unused"></a><a name="2.2"></a>
[2.2](#imports--unused) Remove unused imports from files. Prevents import statement pollution and build-time errors. Some TypeORM entities, for example, with certain relationship in particular cause angular build issues if they were once used as types but the logic has since been removed but the import remained. The offending import is difficult to track down.


## Programming Pattern

<a name="programming-pattern--general"></a><a name="3.1"></a>
[3.1](#programming-pattern--general) Prefer declarative vs. imperative programming patterns where ever possible. Declarative programming is often times far more self-descriptive and readable while having the added benefit of reducing areas of potential bugs. `for` loops do have their place, but they should not be the default go-to's when iterating through data unless there's a good reason to use them (i.e. asynchronicity and `break`ing).

[Reading resource](https://ui.dev/imperative-vs-declarative-programming/)


## White Space

<a name="white-space--blocks"></a><a name="4.1"></a>
[4.1](#white-space--blocks) Borrowed from airbnb's style guide: Leave a blank line after blocks and before the next statement.

```js
// bad
if (foo) {
  return bar;
}
return baz;

// good
if (foo) {
  return bar;
}

return baz;



// bad
const obj = {
  foo() {
  },
  bar() {
  },
};
return obj;

// good
const obj = {
  foo() {
  },

  bar() {
  },
};

return obj;



// bad
const arr = [
  function foo() {
  },
  function bar() {
  },
];
return arr;

// good
const arr = [
  function foo() {
  },

  function bar() {
  },
];

return arr;
```


<a name="white-space--functional-primitive-assignments"></a><a name="4.2"></a>
[4.2](#white-space--functional-primitive-assignments) Leave a blank line between primitive and object (including functions) variable assignments. Short arrays with only primitive values that fit on the same line can be grouped with primitive values.

```js
//bad

let peopleCount = 0;
const spiritAnimals = ['sloth', 'dog', 'panda', 'bird', 'cat', 'honey badger'];
const people = [{
  name: 'aaron',
  ageGroup: 'old'
}, {
  name: 'dan',
  ageGroup: 'old'
}, {
  name: 'edgar',
  ageGroup: 'old'
}, {
  name: 'steph',
  ageGroup: 'old'
}, {
  name: 'paul',
  ageGroup: 'old'
}, {
  name: 'payton',
  ageGroup: 'old'
}];
const addtoCount = () => {
  peopleCount++;
};
const youngifiedPeople = people.map((p, i) => {
  return {...p, ageGroup: 'young', spiritAnimal: spiritAnimals[i]}
});
console.log(youngifiedPeople, peopleCount);


// good

let peopleCount = 0;
const spiritAnimals = ['sloth', 'dog', 'panda', 'bird', 'cat', 'honey badger'];

const people = [{
  name: 'aaron',
  ageGroup: 'old'
}, {
  name: 'dan',
  ageGroup: 'old'
}, {
  name: 'edgar',
  ageGroup: 'old'
}, {
  name: 'steph',
  ageGroup: 'old'
}, {
  name: 'paul',
  ageGroup: 'old'
}, {
  name: 'payton',
  ageGroup: 'old'
}];

const addtoCount = () => {
  peopleCount++;
};

const youngifiedPeople = people.map((p, i) => {
  return {...p, ageGroup: 'young', spiritAnimal: spiritAnimals[i]}
});

console.log(youngifiedPeople, peopleCount);

```