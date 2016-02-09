# List of learning resources

- [test](test)


# Models


## Model class

create a Model class
```
var TodoItem = Backbone.Model.extend({});
```
set model class defaults
```
var TodoItem = Backbone.Model.extend({
    defaults: {
        description: 'Empty todo...',
        status: 'incomplete'
    }
});
```
add methods to model class
```
var TodoItem = Backbone.Model.extend({
    toggleStatus: function(){
        if (this.get('status') == 'incomplete') {
            this.set({ status: 'complete' });
        } else {
            this.set({ status: 'incomplete' });
        }
        this.save();
    }
});
```
add url for restful api to model class
```
var TodoItem = Backbone.Model.extend({ urlRoot: '/todos' });
```

## Model class instance

model class instance
```
var todoItem = new TodoItem(
    {
        description: 'Pick up milk',
        status: 'incomplete',
        id: 1
    }
);
```
model class instance with fetched data from urlRoot
```
var todoItem = new TodoItem({ id: 1 });
```

## Model instance methods

### Get
```
todoItem.get('description');
```

### Set
```
todoItem.set('description', 'What the world needs now');
```

### Fetch
specify url to get data for model
```
todoItem.url = '/todo';
```
populate model from server
```
todoItem.fetch();
```
if urlRoot is specified **GET /todos/1**

else if .url **GET /todo**

### Save
**.save()** - for sync with server

**PUT /todos/1** for update, **POST /todos** for new
```
todoItem.save();
```

### Destroy
destroy item - **DELETE /todos/2**

`todoItem.destroy();`

### JSON
get JSON from model
```
todoItem.toJSON();
```


# Collections


create Collection class
```
var ItemsCollection = Backbone.Collection.extend({ model: TodoItem });
```
create instance of collection
```
var items = new ItemsCollection();
```
get number of models
```
items.length;
```
add item to collection
```
items.add(todoItem);
```
get model instance at index 0
```
items.at(0);
```
get model instancae by id
```
items.get(1);
```
remove model instance
```
items.remove(todoItem1);
```

## Bulk adding

### Reset method
```
var todos = [
    { description: 'Pick up milk', status: 'incomplete' },
    { description: 'Get a car wash', status: 'incomplete' },
    { description: 'Learn Backbone', status: 'incomplete' },
];
items.reset(todos);
```
### Fetch method
```
var items = Bakbone.Collection.extend({ url: '/todos' });
items.fetch();
```

### Collection events
listen for an event on a collection
```
items.on('event-name', function(){
    alert('event-name happened!');
});
```
run the event
```
items.trigger('event-name');
```
special events for collections
```
// triggers when .fetch or .reset is called
items.on('reset', doNothing);
```
make action without triggering
```
items.fetch({ silent: true });
items.reset({ silent: true });
```
remove event listener
```
items.off('reset', doNothing);
```
More special events:
```
add       when model is added to collection
remove    when model is removed from collection
reset     when model reset or fetched
```
Also you can listen to all model events
```
change, change: <attr>, destroy, sync, error, all
```
Events triggered on a model in a collection will also be triggered on the collection

### Iterations
alert each model description
```
items.forEach(function(todoItem){
    alert(todoItem.get('description'));
});
```
build an array of descriptions
```
items.map(function(todoItem){
    return todoItem.get('description');
});
```
filter models by some criteria and return array of items that are incomplete
```
items.filter(function(todoItem){
    return todoItem.get('status') === 'incomplete';
});
```
[list of all iteration methods by Underscore library](http://documentcloud.github.com/backbone/#Collection-Underscore-Methods)


# Views


simple view
```
// simpleView.el == '<div></div>
var SimpleView = Backbone.View.extend({});
var simpleView = new SimpleView();
```
set tag name for root element
```
// <li></li>
var SimpleView = Backbone.View.extend({ tagName: 'li' });
```
set tag name, id and class
```
var TodoView = Backbone.View.extend({
    tagName: 'article',
    id: 'todo-view',
    className: 'todo'
});
```
shortcode for jquery to make thmthng with element
```
todoView.$el.html();
```
create View class
```
var TodoView = Backbone.View.extend({
    render: function(){
        var html = '<h3>' + this.model.get('description') + '</h3>';
        // every view has a top level ELement (this.el)
        $(this.el).html(html);
    }
});
```
create View class instance
```
var todoView = new TodoView({ model: todoItem });
todoView.render();
```
print element to console
```
console.log(todoView.el);
```
All together now
```
var TodoView = Backbone.View.extend({
    tagName: 'article',
    id: 'todo-view',
    className: 'todo',
    template: _.template('<h3><%= description %></h3>')
    render: function() {
        var attributes = this.model.toJSON();
        this.$el.html(this.template(attributes));
    },
    // this is an 
    events: {
        // '<event> <selector>': '<method>'
        'click h3': 'alertStatus'
    },
    // method also in the view
    alertStatus: function(e) {
        alert('Hey, you clicked the h3!');
    }
});
```
In backbone views are responsible for responding to user interaction

example of multiple events in the view
```
var DocumentView = Backbone.View.extend({
    events: {
        "dblclick": "open",
        "click .icon.doc": "select",
        "click .show_notes": "toggleNotes",
        "click .title .lock": "editAccessLevel",
        "mouseover .title .date": "showTooltip"
    }
});
```
list of all jQuery events
```
change, click, dblclick, focus, focusin, focusout, hover, keydown, keypress,
load, mousedown, mouseenter, mouseleave, mousemove, mouseout, mouseover,
mouseup, ready, resize, scroll, select, unload
```
complex template
```
var TodoView = Backbone.View.extend({
    template: _.template('<h3>' +
        '<input type="checkbox" ' +
        '<% if(status == "complete") print("checked") %>/>' +
        '<%= description %></h3>'
    ),
    events: {
        'change input': 'toggleStatus'
    },
    // will be callen every time instance is created
    initialize: function(){
        // rerender view on every changes
        this.model.on('change', this.render, this);
        // remove this view from DOM
        this.model.on('destroy', this.remove, this);
    },
    // this is model logic and thus we should move it to model
    toggleStatus: function(){
        this.model.toggleStatus();
    }
    render: function(){
        this.$el.html(this.template(this.model.toJSON()));
    },
    remove: function(){
        this.$el.remove();
    }
});
```
Templates
```
<script type="text/template" id="surfboard-template">
    <td><%= manufacturer %></td>
    <td><%= model %></td>
    <td><%= stock %></td>
</script>
```
forloop with underscore method each
```
Items.each(function(item){
    $('#table-body').append('<tr>');
});
```

# Events
To listen for an event on a model
```
todoItem.on('event-name', function(){
    alert('event-name happend!');
});
```
run the event
```
todoItem.trigger('event-name')
```
listen for changes
```
todoItem.on('change', doThing);
```
event triggered on change
```
todoItem.set({ description: 'Fill prescription.' });
```
set without triggering event
```
todoItem.set({ description: 'Fill prescription.' }, { silent: true });
```
remove event listener
```
todoItem.off('change', doNothing);
```
### Built-in Events
```
change           when attribute is modified
change:<attr>    listen for a change on particular attribute
destroy          when model destroyed
sync             when sync with server
error            when model save or validation fails
all              Any triggered event
```
### Custom Events
```
var TodoList = new Backbone.Collection.extend({
    initialize: function(){
    this.on('remove', this.hideModel);
},
hideModel: function(model){
    model.trigger('hide');
}
});
```

# Collections & Views
```
var TodoListView = Backbone.View.extend({});
var todoListView = new TodoListView({ collection: items }); 
// first ver
render: function(){
    this.collection.forEach(function(todoItem){
        var todoView = new TodoView({ model: todoItem });
        this.$el.append(todoView.render().el);
    });
}
// ver two
render: function(){
    this.collection.forEach(this.addOne, this);
}
addOne: function(todoItem){
    var todoView = new TodoView({ model: todoItem });
    this.$el.append(todoView.render().el);
}
// updating view after actions with model
initialize: function(){
    this.collection.on('add', this.addOne, this);
    this.collection.on('reset', this.addAll, this);
    // custom event
    this.collection.on('hide', this.remove, this);
}
addAll: function(){
    this.collection.forEach(this.addOne, this);
}
```

# Routers and History!

map URL to action
```
// '<url>': '<action>'
var router = new Backbone.Router({
    routes: { 'todos': 'index' },
    index: function(){

    }
});
```
routes match parameter parts
```
var router = new Backbone.Router({
    router: { 'todos/:id': 'show' },
    show: function(id){

    }
});
```
Examples
```
matcher              | url                  | params
search/:query        | search/ruby          | query='ruby'
search/:query/p:page | search/ruby/p2       | query='ruby', page=2
folder/:name-:mode   | folder/foo-r         | name='foo', mode='r'
file/*path           | file/hello/world.txt | path='hello/world.txt'
```
## Triggering routes
using navigate
```
route.navigate('todos/1', {
    trigger: true,
});
## History
pushState off
```
Backbone.history.start({ pushState: true });
```
define router class
```
var TodoRouter = Backbone.Router.extend({
    routes: {
        "": "index",
        "todos/:id": "show"
    },
    index: function(){
        this.todoList.fetch();
    },
    show: function(id){
        this.todoList.focusOnTodoItem(id);
    },
    initialize: function(options){
        this.todoList = options.todoList;
    }
});
instance of router class
```
var todoList = new TodoList();
var TodoApp = new TodoRouter({todoList: todoList});
```

# App organization
```
var TodoApp = new (Backbone.Router.extend({
    routes: { "": "index", "todos/:id": "show" },
    initialize: function(){
        this.todoList = new TodoList();
        this.todosView = new TodoListView({ collection: this.todoList });
        $('#app').append(this.todosView.el);
    },
    start: function(){
        Backbone.history.start({ pushState: true });
    },
    index: function(){
        this.todoList.fetch();
    },
    show: function(id){
        this.todoList.focusOnTodoItem(id);
    }
}));
```
start an app
```
$(document).ready(function(){
    $(function(){ TodoApp.start() });
});
```