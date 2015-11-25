Frequently Asked Questions
=====================

## Why doesn't the `Link` component from `react-router` work?

react-burger-menu uses [Radium](https://github.com/FormidableLabs/radium) to manage its styles. To use the `Link` component, you need to [wrap it in Radium](https://github.com/FormidableLabs/radium/tree/master/docs/faq#why-doesnt-radium-work-on-somecomponent) first, like this:

```javascript
import React from 'react';
import { stack as Menu } from 'react-burger-menu';
import { Link } from 'react-router';
import Radium from 'radium';

let RadiumLink = Radium(Link);

export default React.createClass({
  render() {
    return (
      <Menu>
        <RadiumLink className="menu-item" to="/home">Home</RadiumLink>
        <RadiumLink className="menu-item" to="/settings">Settings</RadiumLink>
        <RadiumLink className="menu-item" to="/blablabla">Blablabla</RadiumLink>
      </Menu>
    );
  }
});
```