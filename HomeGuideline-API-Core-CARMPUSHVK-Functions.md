```
// Example of a PipeLine structure
[
    "/api/route/path/",

    [
        `<funcLabel>A.functionName(pipeInput) > outputKey: Param1: Param2: subParam31, subParam32`,
        `<funcLabel>A.functionName(pipeInput) > outputKey: Param1: Param2: subParam31, subParam32`
    ],

    { 
        "key1": "config1"
        "key2": "config2",
        "name": "Name of this PipeLine"
    },

    "pipeLineName_InOtherWay"
]

```

### How to use API Core CARMPUSHVK (Common, Controller, Route, Model, Util, Service, View, Config, Hook, context Param) Functions:

- **C**: used for functions defined in linked Controller.
- **A**: used for functions included by config (Controller, Route config) from Core Common function.
- **R**: used for functions defined in linked Route.
- **M**: used for functions defined in linked Model.
- **P**: used for object in Param/Req when pipeline functions called.
- **U**: used for function in Util.
- **S**: used for function in Service.
- **H**: used for function in Hook.
- **V**: used for function in View.
- **K**: used for Config Object.
- **Req**: used for Param Input, when Input flow is asterisk *.


***

### Some Common function A (usually used to verify model field).
- **A.autoId()**: auto create new Mongo Id object.
- **A.autoIncrease(step, model="")**: auto increase this key value with step only.
- **A.autoHash(length = 8)**: auto generate hash string with length.
- **A.isRef(keyPath)**: auto refer value to the Param/Req.
- **A.hashOTP(value, min=101010, max=998899)**: Auto genarate number with min and max.
- **A.autoNumber(value, length=6)**: Auto genarate number with length.
- **A.isIdString()**: check if a Mongo ID String, return string Id.
- **A.isString(min = -1, max = -1)**: check if val is String, max: maximum length, min: minimum length.
- **A.isPath(val)**: check if val is File/Folder path.
- **A.isFile(val)**: check if val is File Name only.
- **A.isDate()**: check if val is Date, return Date type.
- **A.isNow()**: get current Date Time.
- **A.isTime()**: check if val is Time hh:mm:ss or number, 01h01m01s = (01 * 3600) + (01 * 60) + 01 = 3661, return Number, mili-second is point decimal.
- **A.isPhone()**: check if val is Phone format +xxxxxxxx (6-14 digit), return String Phone value.
- **A.isEmail()**: check if val is Email format, return String value.
- **A.isPassword(pass, MinLength, encode)**: check if val is Password format, return String value.
- **A.isNumber(min, max)**: check if val is Decimal number, in range of (min, max) if any side defined, return Number value.
- **A.isInteger(min, max)**: check if val is Integer number, in range of (min, max) if any side defined, return Integer value.
- **A.isBoolean()**: check if val is Boolean format, true or false, return Boolean value.
- **A.isIdArray()**: check if val is Array contain all Id string, return Array if Id String value.
- **A.isArray()**: check if val is Array format, return Array value.
- **A.isObject()**: check if val is Object format, return Object value.
- **A.isNumberEnum(...arrs)**: check if val is Number Enumeration, list on the rest parameters, return Number value.
- **A.isStringEnum(...arrs)**: check if val is String Enumeration, list on the rest parameters, return String value.
- **A.isEnumArray(vals, ...arrs)**: check if vals contains Number/String Enumeration, list on the rest parameters, return vals value.
- **A.isNumberEnumArray(vals, ...arrs)**: check if vals contains Number Enumeration, list on the rest parameters, return vals value.
- **A.isStringEnumArray(vals, ...arrs)**: check if vals contains String Enumeration, list on the rest parameters, return vals value.
- **A.isStringArray(vals, min, max)**: check if this is array of string, every string item limited at min-length, max-length.
- **A.isNumberArray(vals, min, max)**: check if this is array of Number, every number item limited at min-value, max-value if specificed.
- **A.isIntegerArray(vals, min, max)**: check if this is array of Integer, every integer item limited at min-value, max-value if specificed.
- **A.isEnum(...arrs)**: check if val is Number/String Enumeration, list on the rest parameters, return val value.
- **A.isRegex(regex)**: check if val matched regex expression, return String value.
- **A.isAlpha(min = -1, max = -1)**: check if alpha string.
- **A.isAlphaNumeric(min = -1, max = -1)**: check if alpha string or numeric.
- **A.isHexa(length)**: check if it is hexadecimal number, and limit length if specific.
- **A.isUserName()**: check if it is username.
- **A.isShortName(length=1024, collectionName, model1:keyPath1, model2, model3:keypath3, ...(modelN:keyPathN))**: check if it is shortName and uniquized, all model->keyPath could not contain same value.
- **A.isGitMessage()**: check if it is git commit message.
- **A.isGitHash()**: check if it is git commit hash.
- **A.isGitBranch()**: check if it is git branch/tag name.
- **A.isGitName(min, max)**: check if it is git name.
- **A.isIP()**: check if ip address.
- **A.isMAC()**: check if MAC address.
- **A.isURL()**: check if is url.
- **A.isDomain()**: check if is domain.
- **A.isHost()**: check if is Host(domain/ip:port).
- **A.isPort()**: check if is port.
- **A.isColor()**: check if is rgb color.
- **A.isAlphaColor()**: check if is rgba color.
- **A.isRandom(min, max, floor = false)**: Randomize a number from min to max, floor is flag to cut to interger.
- **A.isAny(size=1024)**: check any type of data, but byte length lower or equal to size (default 1024 bytes).
- **A.noneCheck()**: don't/ignore check.

_note: when those function failed checked, it return undefined value._


***

### Some Common function A (usually used to interract with pipe flow).
#### Adjust Object
- **A.mixObject: model : obj** : create new object from obj defination, and verify with model (if specific).
- **A.modifyObject: obj:  ...keys** : same as verifyInput, but dont use model verify.
- **A.shadowObject: ...objs** : shadow one sub-key level all objs object.
- **A.mergeObject: obj0: ...obj1** : merge one sub-key level all objN into obj0.
- **A.mergeFreeObject: arraySameIndex=false, obj0: ...obj1** : merge all key, subkey in objN into obj0.

- **A.trimObject: obj: trimEmptyString=true: trimEmptyObject=true** : remove all empty key-path value.
- **A.flatObject: obj: maxLevel=0** : flat all object and sub object to one level array.
- **A.allKeyObject: obj: maxLevel=0** : get all object/subobject (maxLevel <= 0) key into an array.
- **A.allValueObject: obj: maxLevel=0** : get all object/subobject (maxLevel <= 0) value into an array.


- **A.lookupObject: objs: ...[lookupModel, localKey, lookupKey, saveAsKey, limitSize, ...projectKeys]** : Lookup value by lookupModel and lookupKey, then filling back tho object in objs named by saveAsKey, if limitSize is "object" or -1 it tell lookup function just file first found object as object.
- **A.selectObject: arrs: keyPath: value: matchKeyName='match': restKeyName='rest'** : select object in arrs in array/pipeData by keyPath-value, return object.
- **A.matchObject: arr1: arr2: matchKey1="_id": matchKey2="_id": saveAsKey: ...projectKeys** : search all item in arr2 match with item in arr2 by matchKey1, matchKey2, then project item2 by projestKeys, and finally assign item2 into item1, or merge (saveAsKey null or empty).
- **A.recursiveObject: arrs: childKeyPath** : List all object and object in children array into an array.
- **A.mergeReduceObject: arrs: childKey: keepParent=false** : merge Reduce child item into its parent object, then delete child object.
- **A.purgeReduceObject: arr1: arr2: matchKey1: matchKey2** : purge Reduce child item int arr2, by compare with arr2 by matchKey1, matchKey2.
- **A.groupObject: arrs: keyPath: restKeyName='rest'**: group obj in array/pipeData arrs by keyPath-value, return object.
- **A.limitObject: arrs: keyPath, limitSize, skipFrom**: Limit the size of the object of key-path defined.
- **A.listObject: obj: keyPath: checkKey: checkValue** : loop deeply all object by the path checkKey and collect this object as it was same checkValue.
- **A.findObject: objs: keyPath: equalValue: startIndex=0** : Find objects in objs matched/equal to equalValue.
- **A.findFirstObject: objs: keyPath: equalValue: startIndex=0** : Find first object in objs matched/equal to equalValue.
- **A.verifyObject: model: obj:  ...keys** : verify object structure with defined model structure, and same as verifyInput function, (using 'key-' to remove this key, 'key' or 'key+' to keep this result key, 'key!' to require user must sent to server. Used with model record-type verify)
- **A.unifyObject: obj** : Unified object for remove all duplicated object in array inside input object/pipeData.
- **A.uniquizedObject: obj** : Uniquized all ObjectId string to ObjectId.
- **A.deUniquizedObject: obj** : Deuniquized all ObjectId to ObjectId string.
- **A.transArrayToObject: arrs: keyPath** : transform array to object by keypath.
- **A.collectKVToObject: arrs: key: keyName: valueName** : Transform array to object by {[keyName]: valueName}.
- **A.withObject: obj: keyPath: func** : loop deeply all object by the path and cal the func(Req, pipeData, ctx, parent, pkey) to process the found object.
- **A.checkUniquized: val: model,key: model->key: ...**: Check if val is not exist in any document of any collection model.
- **A.deleteObject: obj: keyPath: checkKey: checkValue** : loop deeply all object by the path checkKey and delete this object as it was  same checkValue.
- **A.replaceObject: arrs: keyPath: checkValue: replaceObject: replaceAll=true: startIndex** : Replace all objects in arrs with replaceObject from position startIndex that matched with keyPath and checkValue.


#### Object Function
- **A.getKObject: obj: keyPath** : get/gather object by keypath.
- **A.setKObject: obj: keyPath: itemValue** : set itemValue into obj by keyPath.
- **A.copyKObject: obj: ... : fromkey, toKey : ...** : copy key in object, unreturned result.
- **A.moveKObject: obj: ... : fromkey, toKey : ...** : move key in object, unreturned result.
- **A.deleteKObject: obj: ...keyPaths** : delete key in object, no result.
- **A.removeKObject: arrs: keySearch: matchedValue** : delete object in arrs when keySearch matched with matchedValue, unreturned result.
- **A.keepKObject: obj: ...keyPaths** : clear all other keys of this obj, only keeps keys in keyPaths.
- **A.cloneObject: obj: fromKey: toKey** : clone object obj to new object.
- **A.verifyKObject: obj: ...: key: keyModels:...** : Verify (if keyname with suffix "!" force to exit flow if invalid assert) key value type of object.


#### Object Get Sub
- **A.subObject: obj: size: skipFrom** : Get sub object from obj by size and skip from position (key position or subitem index).
- **A.copyObject: obj: ...keys** : Create object by copt keys values of obj object.


#### Object Sort
- **A.sortObject: obj: keyPath: ascending=true** : Sort list array/object key obj as stringed-type item.
- **A.sortNumberObject: arrs: keyPath: ascending=true** : Sort list array arrs as numbered-type item.


#### Object Condition
- **A.assertObject: obj: typeAndOr: condictions: failedObject** : assert value by condiction, type is only or/and operand, if the result is failed, flow will be stoped and return failedObject.
- **A.existedObject: obj: keyPath: value: returnFoundObj: returnFalseObj** : check if value existed in obj, then return returnFoundObj, otherwise return returnFoundObj.
- **A.checkObject: obj: typeAndOr: condictions: successObject: failedObject** : check the condictions with typeAndOr, then return successObject or failedObject matching with the result of checking.
- **A.caseObject: obj: ...optObjs** : check the condiction matching with optObjs, optObj defined as pair of (value: object).
- **A.typeObject: obj: mustBeType** : check object must be type such as: string, array, object, empty, emptyString, emptyArray, emptyObject, null, undefined, boolean, number, int/integer, float/double, date, exist.
- **A.indexObject: obj: arrs: foundValue: unfoundValue** : get index of object obj inside array arrs, return foundValue/unfoundValue or index of object.


#### Calculate
- **A.calculate: ops: ...number** : calculate the list param, ops is the operator param. -> return number.
- **A.calculates: ops: ...numbers** : calculate the list param, ops is the operator param. -> return array.
Operator should be, + - * / % ^ << >> | max min ceil floor log exp sqrt rt.


#### Compress Data
- **A.compressData: data: zipType="gzip": keepRaw** : Compress data with zipType, and keepRaw if not match any compression methodology.
- **A.decompressData: data: zipType="gzip": keepRaw** : Decompress data with zipType, and keepRaw if not match any compression methodology.

#### Utilites
- **A.generateUniqueID: randLength=48: embededString** :
- **A.profilingStamp: name: timeIn** : Calculate profiling time of a name.
- **A.printObject: fromKey: toKey** : print object content to console, no result
- **A.jsScript: objContext: jsScript** : Run script in context objContext global.
- **A.sleep: second** : sleep in seconds.
- **A.pause:** : pause application and wait for user action.
- **A.pipeRoute: pipeName: routeName: freezeBody=false** : Run pipeRoute with n time by array object objLoop, freezeBody can be object or true, false.
- **A.loopRoute: pipeName: loopObjs** : include another route by pipeName into this pipe line to run.
- **A.decodeControlLetter: pipeLineName** : call another pipe function.
- **A.responseObject: code=200: obj={}: returnRaw=false: forceStop=false** : Return object to client.

#### String Function
- **A.joinString: joinLetter: ...strings** :
- **A.joinWrapString: joinLetter: BeforeLetter: AfterLetter: ...strings** :
- **A.splitString: splitLetter: ...strings** :
- **A.replaceString: stringParam: searchString: replaceString** :
- **A.formatString: formatString: ...params** : return format/replace string '{{index|name}}', return new string.
- **A.appendString: strs: append** : add append string at the end of strs, and return strs.
- **A.templateString: obj: templateString** : Generate string by template string and obj data.
- **A.md5: str** : get md5 of a string.
- **A.md5: str** : get md5 of a string.
- **A.toBase64: str** : get base64 string from string str.
- **A.fromBase64: str** : get string from base64 string str.


#### Date Function
- **A.dateRangeFromDays: fromDate: toDate: checkOnlyDay=true** : Get list range of date fromDate toDate.
- **A.dateRangeFromMonth: month: year=currentYear: fillFitCalendar=false: sunDayIsFirstDay=true** : Get list range of date in a month, if fillFitCalendar true, it will fill some days at begining and ending to match calendar 7 cells frame.
- **A.dateRangeFromWeek: week: year=currentYear: sunDayIsFirstDay=true** : Get list range of date in a week.
- **A.dateFromDay: date: year: month: day: hour: minute: second** : Create and return a Date type from date items.
- **A.dateComponent: date: sunDayIsFirstDay=true** : Create date component from date (Date or string type)and return every component item of date as year, month, day, hour, minute, second, milisecons, week, dayInWeek, interval, and string.
- **A.dateFillDay: arrs: fromDate: toDate: dateKeyPath: defaultObject: sortAscending=true** : Fill the default object into arrs as there is no object that make day sequence, then sort object by sortAccending.
- **A.dateFillWeek: arrs: fromWeek: toWeek: weekKeyPath: defaultObject: sortAscending=true** : Fill the default object into arrs as there is no object that make week sequence, then sort object by sortAccending.
- **A.dateCompare: date1: date2: compareDayOnly=true** : Compare date1 and date2 return 0 if they equal, 1 if date2 > date1, else return -1 if  date2 < date1.
- **A.dateMinMax: arrs: weekBoundary=false: sunDayIsFirstDay=true: keyPaths** : find minDate and maxDate from the object or array with specific keyPaths.
- **A.dateFillDayIndex: arrs: startDate: scale=1.0, adjust=0.0, ...[keyPath, saveIndeKeyPath]...** : fill date index (start from 0) by compare it with startDate (by number of day), scale could be 1, 7, or 30, adjust means adding value of adjust into result.
- **A.getNumberDay: fromDate: toDate** : return number of day between toDate - fromDate.
- **A.weekRangeFromDate: date: sunDayIsFirstDay=true** : get range day of a week by date type.
- **A.monthRangeFromDate: date: fillFitCalendar=false: sunDayIsFirstDay=true** : get range day of a month, or a calendar month by date type.
- **A.yearRangeFromDate: date** : get range day of a year by date type.


#### Inline Function
- **A.checkMention: newString: oldString: userModel="user": teamModel="team"** : check and return object list for team, user and shortName.


#### Role, Feature Checking
- **A.grantToken: token: permission: expired** : Grant token access for a permission string key, in expired.
- **A.checkGrantToken: token: permission** : Check Grant token access for a permission.
- **A.checkPermission: model='role': idKeyName='roleId': ...permissionKeys** : Check user role in Param.user[idKeyName] with list of permissionKeys.
- **A.checkRole: model: modelIdName: roleModel: ...keys** : Check user access resource by role base.
- **A.checkFeature: model: modelIdName: ...keys** : check the feature is enable or not.
- **A.checkCompanyFeature: ...keys** : check company feature enable or not.
- **A.getView: viewName: extras** : get html view of a defination view.


- **A.checkPathPermission: rolePathModel: listPaths: listKeys: allDocument=false** : Check if those paths on listPaths break the list key in model rolePathModel;
- **A.getUserTeam: projectId: userId** : Get list Teams of this userId/or current logged in user in projectId or current project.
- **A.logActivity: colName="activity": type: subType: refId="_id": refNum="num": content: oldContent: userId="logged user": projectId="currentProject")** : Log this activity as a record into database.


#### Tree Cache
- **A.setTreeCacheValue: group: keyPath: value: expired** : set cached object in tree save-model.
- **A.getTreeCacheValue: group: keyPath: cached=true** : get cached object in tree save-model.


#### Cache Object
- **A.getDBCachedObject: modelName: id: unCached=false: exFilter** : get cached object of from db object.
- **A.setCachedObject: model: key: obj: expired** : set cache object into cached system.
- **A.getCachedObject: model: key** : get cache in cached system.
- **A.setKValue: key: val: expired: rawCached** : set cache object into Redis and cached system.
- **A.getKValue: key: rawCached: mustClear** : get cache in Redis and cached system, mustClear means clear this cached after being read.


#### Adjust Object I/O
- **A.verifyInput: object: collectionName: ...keys** : 'key-' to remove this key, 'key' or 'key+' to keep this result key, 'key!' to require user must sent to server. Used with model record-type verify.
- **A.refactorOutput: bodyData: ...keys** : same as verifyInput param, but dont valid 'key!'.


#### Database Raw Object
- **A.getDBObject: colName: filter** : get database object with filter.
- **A.setDBObject: colName: object** : set new object into database.
- **A.updateDBObject: colName: object: keyName: mustCreate=false** : update (or create new) object into database.
- **A.dbRaw: colName: funcName: ...params** : Call db collection function and return raw object.
- **A.dbCall: colName: funcName: ...params** : Call db collection function and return data object.


#### Database Sub Object
- **A.findSubItem: colName: idKey: keyPath: itemIdKey=_id: groupKey: ...projectKeys** : Find object in an array in document, itemIdKey is the item value of keyPath-value.
- **A.updateSubItem: colName: idKey: keyPath: itemValue: itemPath=_id: isArraySubItem=true: shouldReplace=false** : Update sub object itemValue in array of found document.
- **A.insertSubItem: colName: idKey: keyPath: itemValue** : Insert sub object itemValue into array of found document.
- **A.insertKeysSubItem: colName: idKey: keysObject** : Insert sub objects and their itemValues into array of found document.
- **A.removeSubItem: colName: idKey: keyPath: itemValue: itemPath=_id**: removeMany=false : Remove sub object itemValue from array of found document by keyPath (include itemPath if specific).

 
#### Insert One
- **A.insertOne: collectionName: obj: hasReturn=true** : insert item (obj or pipeData) into Database, hasReturn to return the created item from database.
- **A.insertOneWIndex: srcCollection: localField: foreignField: targetCollection: groupField: obj** :

#### Insert Many
- **A.insertMany: collectionName: insertedData: limitedSize=10** : insert many items (insertedData or pipeData) into Database collectionName.
- **A.insertManyWIndex: srcCollection: localField: foreignField: targetCollection: groupField: objs** :

#### Find One
- **A.findById: collectionName: idKey='_id': newData** : find item in database, idKey is key or object of object '$match' filter, specific newData to writeNew Data when not found.
- **A.findByIdWIndex: routeSrcField: foreignField: targetCollection: groupField: routeTargetField** :

#### Find Many
- **A.findMany: collectionName: key: groupByKey: groupAsIntoKey: dateKey="createdAt": searchTextKey="title"** : find many items in database, key is key or object of object '$match' filter.
- **A.findManyWIndex: routeSrcField: foreignField: targetCollection: groupField** :

#### Find From Multiple Collection
- **A.findByIdFrom: idValue: shouldUnion=true: model1,key1: model2,key2: model3,key3, ...** : Gather data (one/zero object per collection) from many collection.key, return array (union = true) or object (union = false).
- **A.findManyFrom: idValue: shouldUnion=true: model1,key1: model2,key2: model3,key3, ...** : Gather data (many/zero objects per collection) from many collection.key, return array (union = true) or object (union = false).


#### Move/Copy Document from Model to Model
- **A.copyById: idKey: fromCollection: toCollection: +/-: projectKeys: ...** : Copy first data found by idKey from fromCollection model to toCollection model.
- **A.moveById: idKey: fromCollection: toCollection: +/-: projectKeys: ...** : Move first data found by idKey from fromCollection model to toCollection model.
- **A.copyMany: idKey: fromCollection: toCollection: +/-: projectKeys: ...** : Copy all data found by idKey from fromCollection model to toCollection model.
- **A.moveMany: idKey: fromCollection: toCollection: +/-: projectKeys: ...** : Move all data found by idKey from fromCollection model to toCollection model.
- Note: "+/-: projectKeys: ..." is the projects keys likes projectKeys in refactorObject / verifyInput.

#### Collection Key
- **A.removeModelKey: collectionName: idKey='_id': ...listKeys** : Delete model key listKeys for all document matched with filtered by idKey.
- **A.assertModelObject: collectionName: idKey='_id': failedObject** : Assert model object with condition idKey.


#### Update One
- **A.updateById: collectionName: updateData: idKey='_id': shouldCreated=false** : update item in database, idKey is key of object '$match' filter, it insert updateData when not found and shouldCreated=true.
- **A.updateByIdWIndex: routeSrcField: foreignField: targetCollection: groupField: routeTargetField: filterKey="_id", updatedData={}** :

#### Update Many
- **A.updateMany: collectionName: updateData: key='_id': limitedSize=10: shouldCreated=false** : update many items in database, key is key of object '$match' filter, create new item if object not found (when shouldCreated=true).
- **A.updateManyWIndex: routeSrcField: foreignField: targetCollection: groupField: routeTargetField: filterKey='_id': updateData={}** :

#### Delete One
- **A.deleteById: collectionName: updateData: idKey='_id': hardDelete=true** : delete item in database, idKey is key of object '$match' filter.
- **A.deleteByIdWIndex: routeSrcField: foreignField: targetCollection: groupField: routeTargetField: hardDelete=true: filterKey='_id'** :

#### Delete Many
- **A.deleteMany: collectionName: deletedData: key="_id": limitedSize=10: hardDelete=true** : delete many items in database, key is key or object of object '$match' filter
- **A.deleteManyWIndex: routeSrcField: foreignField: targetCollection: groupField: routeTargetField: hardDelete=true: filterKey='_id'** :

#### Find/Delete All
- **A.findAll: collectionName** : find all items in database collection;
- **A.deleteAll: collectionName** : delete all items in database collection;

#### Mongo Commmon
- **A.ID: id** :
- **A.aggregate: collectionName: ... : queryCmds : ...** : Aggregate data pipe from collectionName model.
- **A.aggregateOne: collectionName: ... : queryCmds : ...** : Aggregate data pipe from collectionName model, and return just one first item.
- **A.populate: ... : collectionName: localField: foreignField='_id': saveAsKey:'+/-': projectKeys : ...** : populate the reference object from collectionName model.


***

#### Pagination
- **A.getPaginate: defStart=0: defLength=25: defIndex=0** : get pagination information.
- **A.getMatchQuery: idKey: optionData** : get Match query for database.


***

### File API
#### File Interract
- **A.writeFile: filePath: fileContent: mode=override** :
- **A.readFile: filePath: mode='stream': defValue: contentRange:** : read file in location, contentRange is {start, end}
- **A.pipeFile: filePath: defValue: contentRange:** : pipe file from location ($Res/ : for Resource folder in root src), contentRange is {start, end}
- **A.createFolder: paths: recursive=false** : create folder by given path, created parent folder if not existed (recursive=true).
- **A.readFolder: filePath: searchRegex: excepts: mode: shortInfo=true: recursive=false** : : or listFolder are same): read  folder content, mode is file, folder or any(default).
- **A.readTreeFolder: path: searchRegex** : Read the tree of a folder.
- **A.copyFile: fromPath: toPath: excepts: recursive=true: removeSource=false** : Copy file/folder to another location, do it wit subfolder of not.
- **A.moveFile: fromPath: toPath: excepts: recursive=true** : Move a file/folder to another place, do it with subfolder item or not.
- **A.deleteFile: fromPath: excepts: recursive=true** : Delete file from a path
- **A.fileInfor: filePath: shortInfo=true** : Get file information.
- **A.checkFileExist: fromPath: isFile** : Check filr existed ir not.
- **A.checkPathSecure: ...filepaths** : Check file path has secure or not, example as .. or root splash /.
- **A.fileComponent: filepath** : split filepath to component (ext, name, base, path).
- **A.pathJoin: ...paths** : Join all paths and return joined path.
- **A.pathSplit: path** : Split path into component of folders.
- **A.getDocumentFolder: colName: fromPath: recursive=1: value=false: ...permitKeys** : get list Document from database by fromPath, deeply level with recursive, by value from all key permitKeys.
- **A.getSavedFilePath: path: savePath=""** : get saved path from current context config.
- **A.keepOnlyFileExist: paths: isFile = false** : keep only file or path being existed in the list of paths.


#### File Zip
- **A.zipFile: fromPath: toPath: password='': excepts** : Zip a file or folder to toPath.
- **A.viewZip: fromPath: password='': excepts** : View zip file fromPath content.
- **A.unZipFile: fromPath: toPath: password='': excepts** : Unzip file to toPath.
- **A.zipMultipleFile: parentPath: listFiles: toPath: password='': excepts** : Zip list of file from parentFolder.

#### File System
- **A.chmodFile: fromPath: mode: recursive=false** : Change file/folder access permission for user, group or this own user or other.
- **A.chownFile: fromPath: user: group: recursive=false** : Change file/folder owner.


#### JSON File
- **A.jsonToString: jsonObject** : Parse JSON object to String.
- **A.jsonFromString: str: ctx** : Parse object from JSON String.
- **A.jsonToFile: fromPath: jsonObject: zipType** : Write JSON object to file.
- **A.jsonFromFile: fromPath: defValue: zipType** : Read JSON object from file.
- **A.jsonFromTemplate: obj: template** : Generate json object by user view template defined or json string/object.
- **A.jsonFromAssign: str: lowerKey** : Parse object from cofnig assign String (a=value in every line).
- **A.jsonAppendFile: fromPath: jsonObject: zipType** : Append JSON object into JSON (Array Object) file.
- note: zipType should be one of: false, empty, deflate, gzip or br.


***

#### Shell System Script
- **A.shellExec: cmd: option={}: showLog=false** : Run system command.


***

#### Git File API
- **A.gitShell: replaceObject: cmd: showLog=false: replaceParamObject: shellOption: needTempFolder=false** : call git shell for checking push, pull.
- **A.getKeyFinger: keyData** : get SSH Finger from string, or file.


***

### Cache, UDP SendMessage

- **A.sendUDPMessage: udpData** : send UDP message (string message) to host:port target, see udpData below.
- **A.sendMessage: udpData** : same as A.sendUDPMessage:udpData, see udpData below.
- **A.quickSendUDP: ip: port** : data: Quickly send UDP Message.
- **A.sendCacheMessage: msg: host: port: udpTypeVersion** : send Cache message (string msg) to host:port target.
- **CacheParam.sendMessage: msg: host: port: udpTypeVersion** : save as A.sendCacheMessage.

```
udpData = {
	data		: msg,
	ip		: host,
	port		: port,
	udp		: udpType,
	config		: config,
	sender		: fromSender,
	broadcast	: broadcast,
	compressed	: compressed
}
```

***

### Password function, let enable (route/controller).config.imCodec to use those below function.
- **A.createPassword: password** : create standard password.
- **A.hashPassword: password** : hash a password into encode string password.
- **A.checkPassword: password: encodedPassword** : check password matched with encoded password.

***

### Chat send message, let enable (route/controller).config.imChat
- **(A|Req.func).sendChatUser: eventType, userIds: data: exceptUsers** : send chat message to specific list users Id.
- **(A|Req.func).sendChatGroup: eventType: groupIds: data, exceptUsers** : send chat message to specific list group Id.
- **(A|Req.func).sendChatSocket: eventType: sockDeviceIds: data, exceptDeviceTokens** : send chat message to specific list socket Id.
- **(A|Req.func).getChatGroupDetail: groupModel, groupId**: get group detail.

***

### Send HTTP request to server
- **A.setReqTimeout: timeout** : Set request timeout in second to extend duration of current connection.
- **A.sendData: method: serverUrl: data: header: callback** : send message to server URL, using with sync/await or callback still support both. Remember enable imHTTP config.
- **A.downloadRange: { method, url, data, header, filePath, typeFile='json', partLength, limitPart}** : dowload part of url data, param is an object.
- **A.handleBodyData: config** : handle request body (auto parse) from client, it also call parseBodyData for match case of data type.
- **A.parseBodyData: config: header** : parse request body.
- **A.setCookie: obj: hasEncoded=true** : setcookie value to response to client.


***

### Send SMS, Mail function
- **A.sendSMS: from: to: content** : Send SMS to a phone number via esms.vn service provider.
- **A.sendVoiceSMS: from: to: code** : Send Voice SMS to a phone number via esms.vn service provider.
- **A.sendMultiMail: mailData: mailToList: mailToKey='email': sendIntact=false** : Send mail to multiple users with process template for every user in mailToList.
- **A.sendMail: mailData: sendIntact** : send mail, it cache on database, then send via mail queue.
	- ref: sender: https://github.com/guileen/node-sendmail/blob/master/examples/attachmentFile.js
	- ref: transport: https://nodemailer.com/message/
	- ref: transport: https://nodemailer.com/message/attachments/


***

### Push Message
- **Req.func.pushMessage: listUsers: data: sendIntact** : send FCM push notification to list of userId or device FCM token.
	- ref: https://firebase.google.com/docs/cloud-messaging/concept-options
	- ref: https://firebase.google.com/docs/cloud-messaging/http-server-ref


***

### Doing Agent Task
- **A.startAgentTask: reqObj: config** : start doing Agent command task.
