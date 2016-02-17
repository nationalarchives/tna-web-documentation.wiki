As it seems SourceTree doesn't seem to accommodate adding messages on merge we need to discuss how best to record this information - the testdoc in particular needs to have as much detail on testing - *particularly if a change might have wide reaching effects - e.g. global css changes*

At the moment the documentation has the following requirmnent
* When you merge a ```feature/``` branch into ```develop``` could you please note clearly in the commit description the following.
  * what the update does
  * what pages it affects
  * if it is reliant on any content/acf changes
  * any other important information
  * how the feature can be tested with success/fail criteria

The intention is that when a release is produced it will produce two documents:
### A changelog  
e.g.
```
ADD: New templates for Executive team and Management board pages
FIX: Fix breadcrumbs - make link relative for 'Home' inside breadcrumbs
```
### A testdoc
*silly name but I didn't want it to be a test plan which is something different*
e.g.
```
* Management board pages:
  * create page in WP using the new template
  * confirm page matches requirements
```
