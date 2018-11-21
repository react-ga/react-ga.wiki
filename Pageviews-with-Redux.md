| Author | [@santosh-kore](https://github.com/santosh-kore) |
| --- | --- |
| Usage | Redux Middleware To Capture PageViews For Google Analytics |
| Dependencies | redux, react-ga |

For original PR see: [#307](https://github.com/react-ga/react-ga/pull/307)

### Implementation

```js
import { createStore, combineReducers, applyMiddleware } from 'redux'
import thunk from 'redux-thunk'
import ReactGA from 'react-ga';

ReactGA.initialize('<GA_TRACKING_ID>');
const gaTrackingMiddleware = store => next => action => {
  if (action.type === '@@router/LOCATION_CHANGE') {
    const nextPage = `${action.payload.pathname}${action.payload.search}`;
    trackPage(nextPage);
  }
   return next(action);
};

const trackPage = page => {
  ReactGA.pageview(page);
};

let myApp = combineReducers(reducers)
let store = createStore(
  myApp,
  applyMiddleware(gaTrackingMiddleware)
);
 ```