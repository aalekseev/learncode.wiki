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

    <Router history={hashHistory}>
        <Route path="/" component={Main}>
            <IndexRoute component={Home}/>
            <Route path="playerOne" component={PromptContainer}/>
            <Route path="playerTwo/:playerOne" component={PromptContainer}/>
            ... etc
        </Route>
    </Router>