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
* Current method name: `batch_update_list`
* Bring App method name: `batchUpdateBringList`
* Endpoint: `PUT v2/bringlists/{listUuid}/items`
* no rename required 


***
* Current method name: `saveItem`
* Bring App method name: not available in app, but operation is called to_purchase
* Endpoint: `PUT v2/bringlists/{listUuid}`
* Suggested bring-api name: `save_item`

***

* Current method name: `updateItem`
* Bring App method name: not available in app, but operation is called to_purchase
* Endpoint: `PUT v2/bringlists/{listUuid}`
* Suggested bring-api name: `update_item`
* this method is basically a duplicate of saveItem, maybe remove it

***
* Current method name: `removeItem`
* Bring App method name: not available in app, but operation is called remove
* Endpoint: `PUT v2/bringlists/{listUuid}`
* Suggested bring-api name: `remove_item`

***
* Current method name: `completeItem`
* Bring App method name: not available in app, but operation is called to_recently
* Endpoint: `PUT v2/bringlists/{listUuid}`
* Suggested bring-api name: `complete_item`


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
* no rename required


***

* Current method name: `does_user_exist`
* Bring App method name: `doesUserExist`
* Endpoint: `GET bringusers`
* no rename required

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

## user settings

* Bring App method name: `getAllUserSettings`
* Endpoint `GET bringusersettings/{uuid}`

***

* Bring App method name: `putUserListSetting`
* Endpoint `POST bringusersettings/{uuid}/{listUuid}/{key}`


***


* Bring App method name: `putUserSetting`
* Endpoint `POST bringusersettings/{uuid}/{key}`
