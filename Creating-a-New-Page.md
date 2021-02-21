When you create a new page, go to App.js and add a new Route to the switch linking to your widget.

For example, if your page Component is called MainView, accessible from the url "/", App.js return method should look like:

    return (
      <div className="wrapper">
        <BrowserRouter>
          <Switch>
            <Route path="/">
              <MainView token={token}/>
            </Route>
          </Switch>
        </BrowserRouter>
      </div>
