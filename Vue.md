## Overview

```
// this is model
var data = {
  name: 'Vue.js'
}

// vue instance
var VM = new Vue({
  el: '#example',
  data: data
})
```

## Directives
### v-if
`<p v-if="greeting">Hello!</p>`

## Components
```
var MyComponent = Vue.extend({
  // extension options
})

var myComponentInstance = new MyComponent()
```

## Special properties
### $watch
```
vm.$watch('a', function(newVal, oldVal) {
  // this callback will be called when 'vm.a' changes
})
```

## Lifecycle
### created
This hook called after instance is created
```
var vm = new Vue({
  data: {
    a: 1
  },
  created: function() {
    console.log('a is: ' + this.a)
  }
})
```

### compiled
### ready
### beforeDestroy
`$wm.$destroy()`
### destroyed

## Data Binding
This do not update on change, only initial data
`<span>This will never change: {{* msg}}</span>`

Raw html
`<div>{{{ raw_html }}}</div>`

### Arguments
`<a v-bind:href="url"></a>` maps to data.url, also equals to `href="{{ url }}"`

- __v-bind:class__

- __v-bind:value__

- __v-bind:disabled__

#### .literal
`<a v-bind:href.literal="/a/b/c"></a>` literal string not an regexp extression

## Shorthands

* __v-bind:href__ === `:href`
* __v-on:click__ === `@click`

## Computed props

when you need a hard logic
```
var vm = new Vue({
  el: "#example",
  data: { a: 1 },
  computed: {
    b: function() {
      return this.a + 1
    }
  }
})
```

### Differnese between $watch and computed value
```
var vm = new Vue({
  data: {
    firstName: 'Foo',
    lastName: 'Bar',
    fullName: 'Foo Bar'
  }
})

vm.$watch('firstName', function (val) {
  this.fullName = val + ' ' + this.lastName
})

vm.$watch('lastName', function (val) {
  this.fullName = this.firstName + ' ' + val
})
```
The above code is imperative and repetitive. Compare it with a computed property version:
```
var vm = new Vue({
  data: {
    firstName: 'Foo',
    lastName: 'Bar'
  },
  computed: {
    fullName: function () {
      return this.firstName + ' ' + this.lastName
    }
  }
})
```

### Computed setter
computer values is mostly for getting, but can provide setter when needs
```
computed: {
  fullName: {
    // getter
    get: function () {
      return this.firstName + ' ' + this.lastName
    },
    // setter
    set: function (newValue) {
      var names = newValue.split(' ')
      this.firstName = names[0]
      this.lastName = names[names.length - 1]
    }
  }
}
```

## Classy Stylish
### Binding classes
`<div class="static" v-bind:class="{'class-a': isA, 'class-b': isB}"></div>`
`<div v-bind:class="[classA, classB]"></div>`
`<div v-bind:class="[classA, isB ? classB : '']">`
### Inline styles
`<div v-bind:style="{ color: activeColor, fontSize: fontSize + 'px' }">`

`<div v-bind:style="[styleObjectA, styleObjectB]">`

+ __Autoprefixing__ !

## Conditional Directives
```
<h1 v-if="ok">Yes</h1>
<h1 v-else>No</h1>
```

For multiple elements you can use dummy __template__ element
```
<template v-if="ok">
  <h1>Title</h1>
  <p>Paragraph</p>
</template>
```

### v-show
`<h1 v-show="ok">title</h1>`

- always rendered and always in DOM
- does't support <template> syntax

### v-else
Also work for v-show

__v-show -- v-else doesn't work with custom components__

## List rendering
### v-for
```<ul id="example-1">
  <li v-for="item in items">
    {{ item.message }}
  </li>
</ul>```
#### special $index
Special variable for forloop index
### Direction
- push()
- pop()
- shift()
- unshift()
- splice()
- sort()
- reverse()

### track-by
if list will be replaced with list by an api you can tell vue witch property to track so not rerender list entyrely
```<div v-for="item in items" track-by="_uid">
  <!-- content -->
</div>```

### Caveats with arrays
1. do not set items in array like this - `vm.items[0] = {}`, this brokes sync
2. never modify the length of array like `vm.items.length = 0`

How to deal with it
1. `example1.items.$set(0, {childMsg: 'Changed!'})`
2. `this.items.$remove(item)`

### Loop throught objects props & keys
```<ul id="repeat-object" class="demo">
  <li v-for="value in object">
    {{ $key }} : {{ value }}
  </li>
</ul>```

### Range
```<div>
  <span v-for="n in 10">{{ n }} </span>
</div>```

### Methods