> Example, of course replace with your own flavor

Step and overview of the architecture for developing on the mobile app.

#Creating a New Route
Adding a new tabbed view to the UI.

###Create files
Create a new folder such as `src/routes/my-route/`

It should contain a controller:

```javascript
// src/my-route/my-route.js
export default function MyRouteCtrl() {
  angular.extend(this, {
    // expose properties to view
    foo: 'bar'
  });
}
```
and a view that hooks into ionic's nested tab layout:
```html

<!-- src/my-route/my-route.html -->
<ion-view id="my-route" title="{{ 'my route' | uppercase}}">
  <ion-content class="has-header" has-bouncing='false'>
    {{ vm.foo }}
  </ion-content>
</ion-view>
```

### Define route 
Add your route name into the `views` array at:
/mobile/development/src/routes.js

It should match the name of the folder: `'my-route'`. 
The route is ingested with `require` statements and is now available for each tab.

### Navigate to new route
Call `Nav.go('my-route')`

# Render a React Component
We render a react component at the top of a route. (If the route is simple enough, it's OK keep it in angular world). We expose a unique id to the view and render into its first `<div>` child.

```javascript
// src/my-route/my-route.js
import React from 'react';
import {render, unmountComponentAtNode} from 'react-dom';
import randomstring from 'randomstring';

export default function MyRouteCtrl($scope) {  // inject scope

  let node;
  const id = 'my-route-' + randomstring.generate(8);  // create a unique dom id

  $scope.$on('$ionicView.enter', () => {   // once view is loaded and active
    node = document.getElementById(id).children[0]; // grab target node
    render(<MyRoute/>, node);
  });

  $scope.$on('$destroy', () => {  // teardown
    unmountComponentAtNode(node);
  });

  angular.extend(this, {
    id  // expose id to vm
  });
}

// React component, usually lives in `src/react-components`'
const MyRoute = props => <div className="my-class-name">Hello World</div>
```
```html

<!-- src/my-route/my-route.html -->
<ion-view id="my-route" title="{{ 'my route' | uppercase}}">
  <!-- add unique id and children div to render into -->
  <ion-content id={{vm.id}} class="has-header" has-bouncing='false'>
    <div></div>
  </ion-content>
</ion-view>
```

We can pass angular services into the react component easily:

```javascript

export default function MyRouteCtrl($scope, Nav) {  // inject a service
  // abbreviated
  $scope.$on('$ionicView.enter', () => {
    render(<MyRoute nav = { Nav } />, node); // pass service down as a prop
  });

}

const MyRoute = props =>
  // use it in the component
  <div onClick={ () => props.nav.go('home') }>
    Homepage
  </div>
```

### Dependency Injection vs Module Imports
We try to minimize use of Angular for better migrations paths to Ionic 2 or React Native. 

* import dependencies as ES6 modules via `npm install` rather than `bower install angular-something`.
* create a module instead of a service if you are not reliant on existing services such as `$state` or `$ionicPopup`. Minimize dependency injection.

# Wire in Firebase Data

`src/constants` exports the firebase `refs` to hook into and read data from:
/mobile/development/src/constants.js#L28

We can listen to a ref on value event: 

```javascript
import { refs } from '../../constants';

refs.users.on('value', snapshot => {
  // called every time something changes in the users table
  const data = snapshot.val();
});
```

More often than not, we need to combine and massage the data before rendering it. This is abstracted in rxjs streams that live in `src/models/`. We can import one, subscribe to it, and re-render the component each time the data has changed:

```javascript
// abbreviated src/routes/my-route/my-route.js

import { postsStream } from '../../models/posts';

export default function MyRouteCtrl($scope) {

  let node, sub;
  const id = 'my-route-' + randomstring.generate(8);

  $scope.$on('$ionicView.enter', () => {
    node = document.getElementById(id).children[0];
    sub = postsStream.subscribe(posts => {  // posts with dressed data
       // re-render on each posts change
       render(<MyRoute posts={posts} />, node);
    });

  $scope.$on("$ionicView.beforeLeave", () => {
    sub.unsubscribe();   // stop listening to new values on page exit
  });

  $scope.$on("$destroy", () => {
    unmountComponentAtNode(node);
  });
});

// render the component with latest posts data
const MyRoute = props => {
  const { posts } = props;  // grab data from props;
  return (
    <div className="posts-container">
      { posts.map(post => <span>{post.title}</span>) }
    </div>
  );
}
```

#Role Dependent Tabs
Community Members do not see the compose tab that the designers see.

As such, tabs are rendered conditionally  in `src/home/home.html`, based on the role of the user: /src/routes/home/home.html#L45

Designers and CMs also have different profile pages so the routing is done conditionally in such case. /src/react-components/shared/CommentItem.js#L43
`Nav.goToProfile` requires a `uid` and `isDesigner` values. 
