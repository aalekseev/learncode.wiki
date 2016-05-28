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
```
<div>
  <span v-for="n in 10">{{ n }} </span>
</div>
```

### Methods
To access an event

`<button v-on:click="say('hello', $event)">Submit</button>`
### Event modifiers
`<form v-on:submit.prevent></form>`

`<a v-on:click.stop="doThis"></a>`
### Key Codes
- enter
- tab
- delete
- esc
- space
- up
- down
- left
- right
`<input v-on:keyup.enter="submit">`

`<input @keyup.enter="submit">`

`<input v-on:keyup.13="submit">`

## Form input bindings
`v-model` for two-way bindings

1. input `<input type="text" v-model="message" placeholder="edit me">`
2. checkbox `<input type="checkbox" v-model="checked">` true/false
3. multiple checkboxes needs `data: {checkedNames: []}`

### Dynamic rendered options
```
<select v-model="selected">
  <option v-for="option in options" v-bind:value="option.value">
    {{ option.text }}
  </option>
</select>
```

### non-string values in dynamic forms
```
<input
  type="checkbox"
  v-model="toggle"
  v-bind:true-value="a"
  v-bind:false-value="b">
```

### Params
### lazy
`<input v-model="msg" lazy>` synces after `change` events
### number
`<input v-model="age" number>` i want answer to be a number
### debounce
`<input v-model="msg" debounce="500">` sets a delay

## Transitions
`<div v-if="show" transition="expand"></div>`

can be used with:
- v-if
- v-show
- v-for

__needs css rules__

```
/* always present */
.expand-transition {
  transition: all .3s ease;
  height: 30px;
  padding: 10px;
  background-color: #eee;
  overflow: hidden;
}

/* .expand-enter defines the starting state for entering */
/* .expand-leave defines the ending state for leaving */
.expand-enter, .expand-leave {
  height: 0;
  padding: 0 10px;
  opacity: 0;
}
```

### Dynamic bindings
`<div v-if="show" :transition="transitionName">hello</div>`

```
new Vue({
  el: '...',
  data: {
    show: false,
    transitionName: 'fade'
  }
})
```
### Writing transitions
```
Vue.transition('expand', {

  beforeEnter: function (el) {
    el.textContent = 'beforeEnter'
  },
  enter: function (el) {
    el.textContent = 'enter'
  },
  afterEnter: function (el) {
    el.textContent = 'afterEnter'
  },
  enterCancelled: function (el) {
    // handle cancellation
  },

  beforeLeave: function (el) {
    el.textContent = 'beforeLeave'
  },
  leave: function (el) {
    el.textContent = 'leave'
  },
  afterLeave: function (el) {
    el.textContent = 'afterLeave'
  },
  leaveCancelled: function (el) {
    // handle cancellation
  }
})
```
### Combinate with Animate.css
`<div v-show="ok" class="animated" transition="bounce">Watch me bounce</div>`

```
Vue.transition('bounce', {
  enterClass: 'bounceInLeft',
  leaveClass: 'bounceOutRight'
})
```

### Transitions in forloops
`<div v-for="item in list" transition="stagger" stagger="100"></div>`

- .stagger
- .enter-stagger
- .leave-stagger

## Components!

1. create component
```
var MyComponent = Vue.extend({
  template: '<div>A custom component!</div>'
})
```
2. register component with tag my-component `Vue.component('my-component', MyComponent)`

### Registering components sugar
```
// extend and register in one step
Vue.component('my-component', {
  template: '<div>A custom component!</div>'
})

// also works for local registration
var Parent = Vue.extend({
  components: {
    'my-component': {
      template: '<div>A custom component!</div>'
    }
  }
})
```
### Howto pass a data to component
```
var MyComponent = Vue.extend({
  data: function () {
    return { a: 1 }
  }
})
```
### props. That's how child get data from parent
```
Vue.component('child', {
  // declare the props
  props: ['msg'],
  // the prop can be used inside templates, and will also
  // be set as `this.msg`
  template: '<span>{{ msg }}</span>'
})
```
`<child msg="hello!"></child>` Then you can pass prop from parent like this

### Kebab-case!
```
Vue.component('child', {
  // camelCase in JavaScript
  props: ['myMessage'],
  template: '<span>{{ myMessage }}</span>'
})

<!-- kebab-case in HTML -->
<child my-message="hello!"></child>
```
### Dynamic binded props
```
<div>
  <input v-model="parentMsg">
  <br>
  <child v-bind:my-message="parentMsg"></child>
</div>
```

__This always return string__ `<comp some-prop="1"></comp>`

__but by binding we can pass exression__ `<comp :some-prop="1"></comp>`

### Prop binding with Sync
Two way binding. By default child can't change parent state, so it was'nt accidently mutate parent state
```
<!-- default, one-way-down binding -->
<child :msg="parentMsg"></child>

<!-- explicit two-way binding -->
<child :msg.sync="parentMsg"></child>

<!-- explicit one-time binding -->
<child :msg.once="parentMsg"></child>
```

### Prop validation
```
Vue.component('example', {
  props: {
    // basic type check (`null` means accept any type)
    propA: Number,
    // multiple possible types (1.0.21+)
    propM: [String, Number],
    // a required string
    propB: {
      type: String,
      required: true
    },
    // a number with default value
    propC: {
      type: Number,
      default: 100
    },
    // object/array defaults should be returned from a
    // factory function
    propD: {
      type: Object,
      default: function () {
        return { msg: 'hello' }
      }
    },
    // indicate this prop expects a two-way binding. will
    // raise a warning if binding type does not match.
    propE: {
      twoWay: true
    },
    // custom validator function
    propF: {
      validator: function (value) {
        return value > 10
      }
    },
    // coerce function (new in 1.0.12)
    // cast the value before setting it on the component
    propG: {
      coerce: function (val) {
        return val + '' // cast the value to string
      }
    },
    propH: {
      coerce: function (val) {
        return JSON.parse(val) // cast the value to Object
      }
    }
  }
})
```
type can be
- String
- Number
- Boolean
- Function
- Object
- Array

### Parent-Child communications
- each child has `this.$parent`
- each vue instance has access to `this.$root`
- each parent knows about his childrens `this.$children`

### Child components refs
To get child element from plain js
```
<div id="parent">
  <user-profile v-ref:profile></user-profile>
</div>
```
```
var parent = new Vue({ el: '#parent' })
// access child component instance
var child = parent.$refs.profile
```
### Slots
`<!-- does NOT work -->
<child-component v-show="someChildProperty"></child-component>`
Coz v-show got access for parent only

__Slot__ are dumb component that will be replaced by actual content

template

```
<div>
  <h1>This is my component!</h1>
  <slot>
    This will only be displayed if there is no content
    to be distributed.
  </slot>
</div>
```

component
```
<my-component>
  <p>This is some original content</p>
  <p>This is some more original content</p>
</my-component>
```
ouputs to
```
<div>
  <h1>This is my component!</h1>
  <p>This is some original content</p>
  <p>This is some more original content</p>
</div>
```

### Named slots
```
<div>
  <slot name="one"></slot>
  <slot></slot>
  <slot name="two"></slot>
</div>
```
```
<multi-insertion>
  <p slot="one">One</p>
  <p slot="two">Two</p>
  <p>Default A</p>
</multi-insertion>
```
```
<div>
  <p slot="one">One</p>
  <p>Default A</p>
  <p slot="two">Two</p>
</div>
```

### Dynamic components
```
new Vue({
  el: 'body',
  data: {
    currentView: 'home'
  },
  components: {
    home: { /* ... */ },
    posts: { /* ... */ },
    archive: { /* ... */ }
  }
})
```
```
<component :is="currentView">
  <!-- component changes when vm.currentview changes! -->
</component>
```
### Keep-alive switched off component
```
<component :is="currentView" keep-alive>
  <!-- inactive components will be cached! -->
</component>
```
#### transitions for switching components
```
<!-- fade out first, then fade in -->
<component
  :is="view"
  transition="fade"
  transition-mode="out-in">
</component>
```
```
.fade-transition {
  transition: opacity .3s ease;
}
.fade-enter, .fade-leave {
  opacity: 0;
}
```

### Misc about components
```
<my-component
  v-for="item in items"
  :item="item"
  :index="$index">
</my-component>
```
