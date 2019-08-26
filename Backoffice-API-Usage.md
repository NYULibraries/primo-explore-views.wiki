### [`primo-explore-custom-no-search-results`](https://github.com/NYULibraries/primo-explore-custom-no-search-results)
![Screenshot of primo-explore-custom-no-search-results](./img/custom-no-search-screenshot.png)

* No backoffice values 

### [`primo-explore-search-bar-sub-menu`](https://github.com/NYULibraries/primo-explore-search-bar-sub-menu)

![Screenshot of primo-explore-search-bar-sub-menu](https://github.com/NYULibraries/primo-explore-search-bar-sub-menu/raw/master/screenshot.png)

* No backoffice values 

### [`primo-explore-libraryh3lp-widget`](https://github.com/NYULibraries/primo-explore-libraryh3lp-widget)

![Animation of primo-explore-libraryh3lp widget, demonstrating when opening, typing, and closing the chat](https://github.com/NYULibraries/primo-explore-libraryh3lp-widget/raw/master/.docs/demo-responsive-chat.gif)

* No backoffice values 

### [`primo-explore-getit-to-link-resolver`](https://github.com/NYULibraries/primo-explore-getit-to-link-resolver)

(scheduling potential deprecation as OVP matures)

* Uses code tables defining section headers (e.g. `nui.getit.tab1_check`) -- current implementation uses `brief.results.tabs.details` - [see line](https://github.com/NYULibraries/primo-explore-getit-to-link-resolver/blob/6adff184a5dd3ca11f81119655730954f2649667/src/js/controllers/getitToLinkResolverFullController.js#L11).

### [`primo-explore-nyu-eshelf`](https://github.com/NYULibraries/primo-explore-nyu-eshelf)

![Screenshot of NYU eshelf in brief results](https://github.com/NYULibraries/primo-explore-nyu-eshelf/raw/master/screenshot1.png)

* `pnx.control.recordid[0]` -- external ID used for adding specific records to eshelf

### [`primo-explore-google-analytics`](https://github.com/NYULibraries/primo-explore-google-analytics)

* No backoffice values

### [`primo-explore-custom-login`](https://github.com/NYULibraries/primo-explore-custom-login)

Note: Usage is handled in implementor's configuration files, not the module itself

* In Aleph API: depends on a patron's `bor-status` value.

### [`primo-explore-custom-requests`](https://github.com/NYULibraries/primo-explore-custom-requests)

Note: Usage is handled in implementor's configuration files, not the module itself

#### Availability Status (EZBorrow, ILL)

* `item.itemFields[0]` to inspect circulation status (`Requested`, `Billed as Lost`, etc.)
* `item._additionalData.itemdescription` to see if holdings are unique (if any `itemdescription`s differ, then consider unique holdings)

#### EZBorrow links

* `item.pnx.addata.btitle[0]` for title search
* `item.pnx.addata.au[0]` for author search
* `item.pnx.addata.ristype` inspects if matches type `BOOK` or `BOOKS`

#### ILL link

* `item.delivery.link` -- an array of links; match `link.displayLabel.llnXX` to get corresponding `link.linkURL`) for Open URL

#### AFC

* `item.delivery.holding.subLocation` matches `Main Collection`?
* `item.delivery.holding.libraryCode` matches `BAFC`?
* [Qualtrics form](https://nyu.qualtrics.com/jfe/form/SV_eKBzul896KmAWVL)

#### Other

* `item.request.blocked` for message when no request option is available

### [`primo-explore-custom-search-bookmark-filter`](https://github.com/NYULibraries/primo-explore-custom-search-bookmark-filter)

![Screenshot of primo-explore-custom-search-bookmark-filter](https://github.com/NYULibraries/primo-explore-custom-search-bookmark-filter/raw/master/screenshot.png)

* Can use various code table values (e.g. `nui.menu.librarycard`). Currently, we do not use any in our implementations across view packages

### [`primo-explore-custom-actions`](https://github.com/NYULibraries/primo-explore-custom-actions)

![Screenshot of primo-explore-custom-actions example implementation](https://github.com/alliance-pcsg/primo-explore-custom-actions/raw/master/screenshot.png)

* `pnx.search.recordid[0]` for external ID in usage in external systems