## Resources

- [Step by Step Guide To Building React Redux Apps](https://medium.com/@rajaraodv/step-by-step-guide-to-building-react-redux-apps-using-mocks-48ca0f47f9a#.s7zsgq3u1)
- [A Guide For Building A React Redux CRUD App](https://medium.com/@rajaraodv/a-guide-for-building-a-react-redux-crud-app-7fe0b8943d0f#.g99gruhdz)
- [Using Middlewares In React Redux Apps](https://medium.com/@rajaraodv/using-middlewares-in-react-redux-apps-f7c9652610c6#.oentrjqpj)
- [Adding A Robust Form Validation To React Redux Apps](https://medium.com/@rajaraodv/adding-a-robust-form-validation-to-react-redux-apps-616ca240c124#.jq013tkr1)
- [Securing React Redux Apps With JWT Tokens](https://medium.com/@rajaraodv/securing-react-redux-apps-with-jwt-tokens-fcfe81356ea0#.xci6o9s6w)
- [Handling Transactional Emails In React Redux Apps](https://medium.com/@rajaraodv/handling-transactional-emails-in-react-redux-apps-8b1134748f76#.a24nenmnt)
- [The Anatomy Of A React Redux App](https://medium.com/@rajaraodv/the-anatomy-of-a-react-redux-app-759282368c5a#.7wwjs8eqo)
- [Demystifying React Components State](http://www.sitepoint.com/demystifying-react-components-state/)
- [Tutorial: Let’s Build a Redux Powered React Application](https://stormpath.com/blog/build-a-redux-powered-react-application/)
- [Getting Started With Rx.js: A Gentle Introduction](http://www.barbarianmeetscoding.com/blog/2016/04/11/getting-started-with-rx-dot-js/)
- [Flux for stupid people](http://blog.andrewray.me/flux-for-stupid-people/)
- [Complete Intro to React](http://btholt.github.io/complete-intro-to-react/)
- [Server-Side rendering react components with Python](https://github.com/markfinger/python-react)
- [Universal React with server-side rendering](https://medium.com/@firasd/quick-start-tutorial-universal-react-with-server-side-rendering-76fe5363d6e#.61nsi5r3v)
- [Testing in React](https://medium.com/javascript-inside/testing-in-react-getting-off-the-ground-5f569f3088a#.ohi3hj213)

## React

`<Child>12 PM</Child>` can be accessed as `{this.props.children}`

    <Child>
        <Subchild />
        <SubSub />
    </Child>

Also can be acessed as `{this.props.children}` == `[<Subchild />, <SubSub />]`

`window.location.replace('google.com')` redirect browser to another url

## Router

`npm install --save react-router`

`app/config/routers.js` config routers in React


    var React = require('react'),
        ReactRouter = require('react-router'),
        Router = ReactRouter.Router,
        Route = ReactRouter.Route,
        IndexRoute = ReactRouter.IndexRoute,
        hashHistory = ReactRouter.hashHistory,
        Main = require('../components/Main'),
        Home = require('../components/Home');
    var routes = (
        <Router history={hashHistory}>
            <Route path="/" component={Main}> // this component will be on all pages
                <IndexRoute component={Home}/> // this route will if route not match anything listing below
                <Route path="playerOne" header="PlayerOne" component={PromptContainer}/> // we can pass a prop to component {this.props.router.header}
                <Route path="playerTwo/:playerOne" component={PromptContainer}/> // this.props.routeParams.playerOne
                ... etc
            </Route>
        </Router>
        )

    module.exports routes;

`components/Home.js`

    var React = require('react')

    var Home = React.createClass({render: function(){ return <div>Home</div>; }});

    module.exports = Home;

`index.js`

    var React = require('react');
    var ReactDom = require('react-dom');
    var routes = require('./config/roots');

    ReactDom.render(routes, document.getElementById('app'));

## Stainless Functional Component

if component only rendering UI it can be rewriten as function

    function HelloWorld (props) {
        return (
              <div>Hello {props.name}</div>
        )
    }

    HelloWorld.PropTypes = {
        username: PropTypes.string.isRequired
    };

    ReactDOM.render(<HelloWorld name='Tyler' />, document.getElementById('app'))

## PropTypes
is middle between strict and dynamic typing

    var React = require('react')
    var PropTypes = React.PropTypes
    var Icon = React.createClass({
        propTypes: {
            name: PropTypes.string.isRequired,
            size: PropTypes.number.isRequired,
            color: PropTypes.string.isRequired,
            style: PropTypes.object
        },
        render: function(){
            return (<Icon
                name='fontawesome|facebook-square'
                size={70}
                color='#3b5998'
                style={styles.facebook} />)
        }
    });

### Link
`var Link = require('react-router').Link`

`<link to="/playerOne"><button>Go</button></Link>`

### 123
`onClick={this.update_state}`, `onChange={this.update_state}`, `onSubmit={this.update}`

`this.setState({username: 'Go'})`

`func_on_change: function(event){ this.setState({username: event.target.value; }) }`

### Prevent default

`func_on_submit: function(event){ event.preventDefault; }`

### Containers vs UI Components

`components/`

`containers/`

Containers has business logic in it. and render state is for rendering ui

    render (
        <Profile
            name={this.props.name}
            route={this.context.route} />
    )

## Set some default props

  var Loading = React.createClass({
    getDefaultProps: function () {
      return {
        text: 'Loading'
      }
    },
    render: function () {
      ...
    }
  })

## Set initial state

    var Login = React.createClass({
        getInitialState: function () {
            return {
              email: '',
              password: ''
            }
        },
        render: function () {
            ...
        }
    })

## Get some data from Ajax when component is mounted

    var FriendsList = React.createClass({
        componentDidMount: function () {
            return Axios.get(this.props.url).then(this.props.callback)
        },
        render: function () {
            ...
        }
    })

## Setup listeners

    var FriendsList = React.createClass({
        componentDidMount: function () {
            ref.on('value', function (snapshot) {
                this.setState({
                friends: snapshot.val()
            })
        })
    },
    render: function () {
        ...
    }
    })

## Remove any listeners (teardown)

    var FriendsList = React.createClass({
        componentWillUnmount: function () {
            ref.off()
        },
        render: function () {
            ...
        }
    })

## Get access to router from component

    var CM = React.createClass({
        contextTypes: {
            router: React.PropsTypes.object.isRequired
        },
        render:
            ....
    });

`this.context.router.push({pathname: '/buttle', query: {someProp: 1, anotherProp: 2}}, state: { playersInfo: this.state.playersInfo})`

get query from route object `this.props.location.query`

## Loader

    var CM = React.createClass({
        getInitialState: function(){
            return {
                isLoading: true,
            }
        },
    });

## Binding & this keyword

###Implicit binding

`var person = {name: "anton", sayName: function(){ console.log(this.name); }};`

### Explicit Binding
`CALL`, `APPLY`, `BIND`

`CALL` invokes function with context and args `sayName.call(person, arg1, arg2)`

`APPLY` is like `*args` in python `sayName.apply(person, args_array)`, also invokes function

`BIND` returns function that can be called later `var newFunc = sayName.bind(person, arg1, arg2)`

## New Binding

    // Constructor
    var Animal = function(name){
        // this = {}
        this.name = name
    };

## Window Binding

if we invoke say name without context - context will be - WINDOW. so if we `window.name = 'Alex'` and then `sayName()`, it will be 'Alex'

## Axios
`npm install --save axios`

`utils/githubHelpers.js`

    var axios = require('axios');
    var param = "?client_id" + id + "&client_secret" + secret;
    function getUserInfo(username){
        // returns promis
        return axios.get('https://api.github.com/users/' + username + param);
    }

    var helpers = {
        getPlayersInfo: function(players){
            return axios.all(
                // returns array of promises
                players.map(function(username){ return getUserInfo(username); })
                // when promises are done - return result
            ).then(function(info){ return info.map(function(user){ return user.data; }); }).catch(function(err){ console.warn('Error in getPlayersInfo', err) });
        }
    };

    module.exports = helpers;

## How Tyler works with styles

`styles/styles.js`

    var styles = { transparentBg: {opacity: 0 }};
    module.exports = styles;

`var styles = require('../styles')`

`style = {styles.transparentBg}`

## Templating

    <div>
        {user.name && <li>User: {user.name}</li>}

## Animation

`npm install --save react-addons-css-transition-group`

For webpack

`npm install --save-dev css-loader style-loader`

With this we can make `require('../main.css')` and this style will be applied on this component

    module: {
        loaders: [
            {test: /\.js$/, include: __dirname + '/app', loader: 'babel-loader'},
            {test: /\.css$/, loader: 'style-loader!css-loader'}
        ]
    }


    var ReactCssTransitionGroup = require('react-addons-css-transition-group');
    require('../main.css');

    return(
        <ReactCssTransitionGroup
            transitionName="appear"
            transitionEnterTimeout={500}
            transitionLeaveTimeout={500}>
            {this.props.children}
       <ReactCssTransitionGroup />
    )

## React Clone Element
Allow clone element and ad to it new props

`{React.cloneComponent(this.props.children, {key: this.props.location.pathname})}`
