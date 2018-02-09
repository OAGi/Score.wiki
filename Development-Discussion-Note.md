
# 2018-02-08 
## Module Management
* End user can only edit its own module. => Change to “an end user can edit any end user’s module”.
* OAGIS user can edit any OAGIS module.
* OAGIS user can edit End user module. => Disable this.
* Enhancement
   * Show the module info as a tree table.
   * Allow copy/paste
   * Cannot create folder separately because we don’t store folder. A folder has to be created as part of the module creation.
## Release Management
* Change to the logic when deleting a draft release -> When deleting a draft release the user has an option to push the state of all the changes included in the release back to the candidate state. The user can then take any of them back to the editing state and delete.
* What happen when there are multiple draft releases? Is deletion of the non-latest draft release allowed?
* When picking components into the release, if there are multiple revisions during the release only the latest one is shown for picking. The previous revision is left untouched, i.e., kept for record.

## Association
* We spent a lot of time talking about changing the location of the association. We found that if we only allow R1 of the association that is in editing state to be moved, we should be able to support that without creating revisions of unmoved associations.
* We also took into consideration the need for association deletion, which may occur even with the backward compatibility change intention such as the case of refactoring an association to a based ACC. We thought that there is no way to support this without revising the ACC and its associations altogether. I.e., how do we know, in which ACC revision the association was deleted. But it seems like this can cause the problem even when an association or ASCCP or BCCP is revised multiple time during the release as well - and just checking out all the associations along with an ACC is not gonna solve this situation. We still need to think more about this.

Maybe we cannot allow multiple revisions during a release. Or revisions that are not release should be deleted. 


