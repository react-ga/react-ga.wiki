| Author | [@juliaqiuxy](https://github.com/juliaqiuxy) |
| --- | --- |
| Usage | Triggers a pageview when the route is hit. |
| Dependencies | react-router: ^4.0.0 |

For full thread see: [#122](https://github.com/react-ga/react-ga/issues/122)

### Implementation
```js
import withTracker from './withTracker';

ReactDOM.render(
  <Provider store={store}>
    <ConnectedRouter history={history}>
      <Route component={withTracker(App, { /* additional attributes */ } )} />
    </ConnectedRouter>
  </Provider>,
  document.getElementById('root'),
);
```

### Code
```js
import React, { Component, } from "react";
import GoogleAnalytics from "react-ga";

GoogleAnalytics.initialize("UA-0000000-0");

const withTracker = (WrappedComponent, options = {}) => {
  const trackPage = page => {
    GoogleAnalytics.set({
      page,
      ...options,
    });
    GoogleAnalytics.pageview(page);
  };

  // eslint-disable-next-line
  const HOC = class extends Component {
    componentDidMount() {
      // eslint-disable-next-line
      const page = this.props.location.pathname + this.props.location.search;
      trackPage(page);
    }

    componentDidUpdate(prevProps) {
      const currentPage =
        prevProps.location.pathname + prevProps.location.search;
      const nextPage =
        this.props.location.pathname + this.props.location.search;

      if (currentPage !== nextPage) {
        trackPage(nextPage);
      }
    }

    render() {
      return <WrappedComponent {...this.props} />;
    }
  };

  return HOC;
};

export default withTracker;

```

With react hooks:

```js
import React, { useEffect } from "react";
import ReactGA from "react-ga";

export const withTracker = (WrappedComponent, options = {}) => {
  const trackPage = page => {
    ReactGA.set({
      page,
      ...options
    });
    ReactGA.pageview(page);
  };

  const HOC = props => {
    useEffect(() => trackPage(props.location.pathname), [
      props.location.pathname
    ]);

    return <WrappedComponent {...props} />;
  };

  return HOC;
};

```

React Hooks [TypeScript]
```tsc
import React, { useEffect } from "react";
import { RouteComponentProps } from "react-router-dom";

import { useAnalytics } from "./context";

export const withTracker = <P extends RouteComponentProps>(
  WrappedComponent: React.ComponentType<P>,
  extra = {},
) => {
  const analytics = useAnalytics();

  return (props: P) => {
    useEffect(() => {
      analytics.trackPage({
        hash: props.location.hash,
        pathname: props.location.pathname,
        search: props.location.search,
        extra,
      });
    }, [props.location.pathname]);

    return <WrappedComponent {...props} />;
  };
};
```