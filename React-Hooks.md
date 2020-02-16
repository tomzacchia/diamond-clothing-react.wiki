# Why
I recently read a blog posts about Hooks and came across the following written by [Duggie Mitchell](https://blog.bitsrc.io/why-we-switched-to-react-hooks-48798c42c7f):

> "[...]. Hooks let you always use functions instead of having to constantly switch between functions, classes, higher-order components, and render props."

I really liked the fact that the author justifies the use of hooks by stating that it effectively makes it easier for others to read our code. Based on what I have read elsewhere Hooks allow React devs to use functional components and make use of class based component features such as internal state and lifecycle methods. I wanted to explore how I could use hooks in the Diamond Clothing Co. project and detailed below is a refactor that actually made me smile quite a bit.

# Before

- [App Component](https://github.com/tomzacchia/ecommerce-project/blob/ff01a3f7dcb8c80a2b9340caef0085f9cef9bdaa/src/App.jsx)

When the application is loaded for the first time it is possible that a user is already logged in. Firebase uses indexDB to cache information related to the currently logged in user and this data is persisted such that it still exists on refresh or re-visits. As such in the App component, using the `componentDidMount` lifecycle method, an action is dispatched which in turns triggers a saga and eventually if the cached user is validated by Firebase they are "logged-in" into the application. Additionally in `componentDidUpdate` if the location prop changes the scroll position of the window is reset to (0,0) - this is actually something that I did not think about implementing until I noticed that on page changes sometimes the user would not even see titles.

```javascript
  componentDidMount() {
    const { verifyLoggedInUser } = this.props;
    verifyLoggedInUser();
  }

  componentDidUpdate(prevProps) {
    const { location: newLocation } = this.props;
    if (newLocation !== prevProps.location) {
      window.scrollTo(0, 0);
    }
  }
```

# After 
- [App Component](https://github.com/tomzacchia/ecommerce-project/blob/4afeac7e9821014204b8e8a8dab978321bac67e8/src/App.jsx)

The useEffect hook that scrolls the user back to position (0,0) made me smile because of its simplicity. I spent a good 10 minutes Goggling "How to implement componentDidUpdate using React hooks?" only to realize that by specifying the second argument of `useEffect` this hook is effectively the same as the `componentDidUpdate` lifecycle. The use of useEffect means that no if statement is required and at the same time there is no need to destructure `location` from `this.props` since it is destructured in the component's function definition. It made me laugh how simple this approach was compared to that of lifecycle methods.

```javascript
  useEffect(() => {
    verifyLoggedInUser();
  }, [verifyLoggedInUser]);

  useEffect(() => {
    window.scrollTo(0, 0);
  }, [newLocation]);
```
 