| Author | [@musacoli](https://github.com/Musacoli) |
| --- | --- |
| Usage | Triggers a pageview whenever the route changes via history. |
| Dependencies | react-router-dom: ^4.0.0 |

### Implementation (App.js)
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
    <Components>
    {children}
   </Components>
  )
};

export default App;
```

### Functional Code (analyticsTracker.js)
```js
import React, { useEffect } from 'react';
import ReactGA from 'react-ga';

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
```