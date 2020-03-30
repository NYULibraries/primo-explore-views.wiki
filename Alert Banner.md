## Adding an Alert Banner

For a bare minimum implementation of an alert banner see the following gist: https://gist.github.com/barnabyalter/1f38846a8e0d768831640ab73acc7a94

### Implement an Alert Banner on a view

```js
// main.js
...
import topAlert from 'Common/js/topAlert';
import topAlertConfig from 'Common/js/topAlertConfig';
...

app.
...
  .constant(topAlertConfig.name, topAlertConfig.config)
  .component('prmTopbarAfter', topAlert)
...
```

#### Configuring

The above implementation uses the default config in the `common` folder, which at the time of writing looks as follows:

```js
export default {
  name: 'customTopAlertConfig',
  config: 
    {
      alert_text: "{custom.banner_value1}",
      alert_url: "{custom.banner_value2}",
      alert_see_more_text: "See more",
    }
};
```

Where:

- `alert_text` = the text of the alert banner, either literal or if wrapped in curly braces a reference to a Back Office value
- `alert_url` = the URL of the See More at the end of the alert banner text, either literal or if wrapped in curly braces a reference to a Back Office value
- `alert_see_more_text` = the text displaye in the See More link

This can be configured per insitution by making a copy of the above config in the insitution view package folder `{$VID}/js/topAlertConfig.js`. Make sure you import from this location as well in `main.js`:

```js
import topAlertConfig from './topAlertConfig';
```

### Styling the Alert Banner

By default the styles live at the `CENTRAL_PACKAGE` level, so if specific `vid`s require specific banner implementations you'll have to make thoses changes per view package:

```scss
// main.scss
primo-explore-top-alert .bar.alert-bar {
  font-size: 18px;
  font-weight: 700;
  border-color: #F89763;
  background-color: #F89763 !important;
}
```
