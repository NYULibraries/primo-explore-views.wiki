There are many user-contributed packages that could be implemented for additional functionality:

https://github.com/search?q=primo-explore

These are some of the ones we've developed and/or implemented:

## Custom no search results page

https://www.npmjs.com/package/primo-explore-custom-no-search-results

## NYU e-Shelf

https://www.npmjs.com/package/primo-explore-nyu-eshelf

## Make logo clickable to any external link

https://www.npmjs.com/package/primo-explore-clickable-logo-to-any-link

## Add libraryh3lp widget

https://www.npmjs.com/package/primo-explore-libraryh3lp-widget

## Add GetIt link to external link resolver

https://www.npmjs.com/package/primo-explore-getit-to-link-resolver

## Add custom library card menu

https://www.npmjs.com/package/primo-explore-custom-library-card-menu

## Add custom search bookmark filter menu

https://www.npmjs.com/package/primo-explore-custom-search-bookmark-filter

## Add custom pushTo actions

https://www.npmjs.com/package/primo-explore-custom-actions

## Add a nav menu under the search bar

https://www.npmjs.com/package/primo-explore-search-bar-sub-menu

## Hide permalink and add placeholder text

You can add the following recipe to your `CENTRAL_PACKAGE` to hide permalinks for certain views and then actively enable the permalink on the specific view:

### `CENTRAL_PACKAGE`

#### `js/permalinkPlaceholder.js`

```javascript
export let permalinkPlaceholder = angular
  .module('permalinkPlaceholder', [])
  .controller('permalinkPlaceholderController', ['$scope', '$location', function($scope, $location) {
    this.$onInit = () => {
      $scope.viewName = $location.search().vid.split('-NUI')[0];
    };
    // Hide permalink for the following VIDs: NYU-NUI
    $scope.hidePermalink = () => {
      return !['NYU'].includes($location.search().vid);
    };
  }])
  .component('permalinkPlaceholder', {
    controller: 'permalinkPlaceholderController',
    template: `
              <div ng-if="hidePermalink()" class="send-actions-content-item layout-column" layout="column" layout-align="center center">
                <md-content class="layout-fill layout-padding layout-wrap _md md-primoExplore-theme">
                  <div class="container">
                    <md-content layout="row">
                      <div flex="10" layout="column" layout-align="center center">
                        <prm-icon style="z-index:1" icon-type="svg" svg-icon-set="alert" icon-definition="ic_warning_24px"></prm-icon>
                      </div>
                      <div flex="90" layout="column">
                        <p>The Permalinks feature isn’t available in BobCat Beta, but will be when we release the new BobCat.</p>
                        <p>Use  <a ng-href="http://bobcat.library.nyu.edu/primo_library/libweb/action/search.do?vid={{ viewName }}">BobCat Classic</a> for persistent links to catalog items. </p>
                      </div>
                    </md-content>
                  </div>
                </md-content>
              </div>
              `

  });
```

#### `js/main.js`

```javascript
import { permalinkPlaceholder } from './permalinkPlaceholder';

let app = angular.module('centralCustom', [
                                        'angularLoad',
                                        'permalinkPlaceholder'
                                      ]);

app
  .component('prmPermalinkAfter', {
    template: '<permalink-placeholder></permalink-placeholder>'
  })
```

#### `css/main.scss`

```scss
// Force hiding of permalink
prm-permalink > div {
  display: none !important;
}
```

### `NYU-NUI`

```scss
// Force permalink to Display
prm-permalink > div {
  display: block !important;
}
```
