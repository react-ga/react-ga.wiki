## withPageView

| Author | [@sergeybekrin](https://github.com/sergeybekrin) |
| --- | --- |
| Usage | Triggers a pageview when a component is mounted. |
| Dependencies | hoist-non-react-statics: ^1.2.0 |

### Implementation
```js
const ProductPage = () => (
  <div>{/* ... */}</div>
);

module.exports = withPageView(ProductPage/*, '/some/optional/url/param' */);
```

### Code
```js
function withPageView(WrappedComponent, path) {
  var _this = this;
  var childCompName = WrappedComponent.displayName
    || WrappedComponent.name
    || 'Component';
  var WithPageViewHoC = createReactClass({
   componentDidMount: function () {
      const location = path || window.location.pathname + window.location.search;
      _this.set({ page: location });
      _this.pageview(location);
    },
   render: function () {
      return React.createElement(WrappedComponent, this.props);
    }
  });

  WithPageViewHoC.displayName = 'withPageView(' + childCompName + ')';

  return hoistStatics(WithPageViewHoC, WrappedComponent);
}
```