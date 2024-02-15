## lists methods

* Current method name: `loadLists`
* Bring App method name: `loadListsForUserRx`
* Endpoint: `GET bringusers/{uuid}/lists`
* Suggested bring-api name: `load_lists`

### Other methods available in App:
* `createUserBringList`
* `exitFromBringList`
* `removeFromBringList`
* `updateBringListMetaData`

## list content methods

* Current method name: `getItems`
* Bring App method name: `getBringList`
* Endpoint: `GET v2/bringlists/{listUuid}`
* Suggested bring-api name: `get_list`

***

* Bring App method name: `batchUpdateBringList`
* Endpoint: `PUT v2/bringlists/{listUuid}/items`
* bring-api name: `batch_update_list` 

## item details

* Current method name: `getAllItemDetails`
* Bring App method name: `getAllItemDetailsOfAList`
* Endpoint: `GET bringlists/{uuid}/details`
* Suggested bring-api name: `get_all_item_details`
### Other methods available in App:
* `addItemDetails`
* `deleteAssignedTo`
* `deleteUserItemIconId`
* `loadItemDetails`
* `removeImageFromItemDetail`
* `removeItemDetails`
* `searchItemDetails`
* `updateAssignedTo`
* `updateUserItemIconId`
* `updateUserSectionId`
* `uploadItemDetailImage`
## account

* Current method name: `login`
* Bring App method name: `login`
* Endpoint: `POST v2/bringauth`
* no change required


***

* Current method name: `checkemail`
* Bring App method name: `doesUserExist`
* Endpoint: `GET bringusers`
* Suggested bring-api name: `does_user_exist` (already PEP8 compliant)

### Other methods available in App:
* `magicLogin`
* `migrateFromV1`
* `retrieveNewAccessToken`
* `signUp`
* `signUpAnonym`
* `socialSignIn`

## notifications

* Current method name: `notify`
* Bring App method name: `postNotification`
* Endpoint: `POST v2/bringnotifications/lists/{listUuid}`
* Suggested bring-api name: no change