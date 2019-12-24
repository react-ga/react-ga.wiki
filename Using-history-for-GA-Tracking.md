| Author | [@musacoli](https://github.com/Musacoli) |
| --- | --- |
| Usage | Triggers a pageview whenever the route changes via history. |
| Dependencies | react-router-dom: ^5.1 |

### Implementation 1 - logPageView (App.js)
```js
import { useEffect } from 'react';
import { useHistory } from 'react-router-dom'
import { logPageView } from './analyticsTracker';

const App = () => {
  const history = useHistory();
  useEffect(() => {
    logPageView(history);
  }, [history]);

  return (
    // Application components content
    <div>
      {children}
    </div>
  )
};

export default App;
```

### Implementation 2 - withTracker-HOC (App.js)
```js
import { withTracker } from './analyticsTracker';

const App = () => {

  return (
    // Application components content
    <div>
      {children}
    </div>
  )
};

export default withTracker(App);
```

### Functional Code (analyticsTracker.js)
```js
import React, { useEffect } from 'react';
import ReactGA from 'react-ga';
import { useHistory } from 'react-router-dom';

export const initializeGA = () => {
  ReactGA.initialize('UA-100000000-1');
};

export const logPageView = (history) => {
  history.listen((location) => {
    const page = location.pathname || window.location.pathname;
    ReactGA.set({ page: page });
    ReactGA.pageview(page);
    console.log(`Page View logged for: ${page}`);
  });
};

export const withTracker = (WrappedComponent) => {

  return (props) => {
    const history = useHistory();

    useEffect(() => {
      logPageView(history);
    }, [history]);

    return <WrappedComponent {...props} />;
  };
};
```

If in development mode and want to view GA logs, set `{ debug: true }` [more info]
(https://www.npmjs.com/package/react-ga#example)

```
ReactGA.initialize('UA-000000-01', { debug: true })
```