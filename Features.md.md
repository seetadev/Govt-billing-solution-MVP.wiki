### Description of features ###
-------------
| Feature             | Function name 			| File name | Service          | Function        |
| --------------------| ------------------------| --------- | ---------------- | --------------- |
| Print               | `print(option)`			| menu.ts   | -                |  -              |
| Email               | `email(option)`			| menu.ts   | -                |  -              |
| Export as CSV 	  | `exportAsCsv()`			| menu.ts   | -                |  -              |
| Save as             | `saveAs()`				| menu.ts   | local-service.ts | `saveFile()`    |
| Save                | `updateFile()` 			| menu.ts   | local-service.ts | `saveFile()`    |
| List local files    | `loadLocalFiles()`		| list.ts   | local-service.ts | `getAllFiles()` |
| Edit local file     | `editFile(file)`		| list.ts   | local-service.ts | `getFile()`     |
| Delete local file   | `deleteFile(file)`		| list.ts   | local-service.ts | `deleteFile()`  |
| Search file         | `getResults(ev: any)`	| list.ts   | local-service.ts | `getAllFiles()` |
| Export as PDF       | `exportAsPDF(option)`	| menu.ts   | cloud-service.ts | `createPDF()`   |
| Share PDF           | `share()`				| menu.ts   | cloud-service.ts | `createPDF()`   |
| Login/Register      | `toggleSettings()`		| menu.ts   | cloud-service.ts | `auth()`        |
| Save to server      | `saveToServer()`		| menu.ts   | cloud-service.ts | `saveToServer()`|
| List server files   | `loadServerFiles()`		| list.ts   | cloud-service.ts | `listFiles()`   |
| Move multiple files | `moveToServer()`		| list.ts   | cloud-service.ts | `saveMultiple()`|
| Move files to local | `moveToLocal()`			| list.ts   | -                | -               |
| Add Logo from Server| `addLogo()`				| menu.ts   | cloud-service.ts | `putLogoURL()`  |
| Rm Logo from Server | `addLogo()`				| menu.ts   | -                | -				 |
| Password protected  | `saveAsPassword()`		| menu.ts   | local-service.ts | -				 |
| Undo				  | `sheetUndo()`			| sheet-options.ts | AppGeneral.js | `undo()`    |
| Redo 				  | `sheetRedo()`			| sheet-options.ts | AppGeneral.js | `redo()` 	 |
| Sheet Options-Color | `updateColor()`			| sheet-options.ts | AppGeneral.js | `changeSheetColor()` |
| Sheet Options-Font  | `updateFont()`			| sheet-options.ts | AppGeneral.js | `changeFontSheet()`  |
| Sheet Options-Scheme| `updateScheme()`		| sheet-options.ts | AppGeneral.js | `executeCommand()`   |

Note: In order to work on the Data entry(prompt) portion, please refer to the `socialcalc` npm module located at *node_modules/socialcalc*. SocialCalc.js and AppGeneral.js  contains the code for displaying prompt and saving the entry in the spreadsheet. 


### Backup files from Ionic 1 ###
-------------
[Storage](http://ionicframework.com/docs/v2/storage/) in Ionic 2 uses SQLite, IndexedDB or WebSQL to store key-value pairs and JSON objects instead of local storage (Ionic 1). For retrieving files stored in Ionic 1, old files are copied from localstorage to IndexedDB and later removed from the localstorage to avoid conflicts.

	app.component.ts --> AppGeneral --> getAllOldFiles()

The implementation is as follows:
```
	AppGeneral.getAllOldFiles().then(files =>{
		if(!files || files.length <= 0) return;
        for(var i in files){
          var filename = i;
          var filedata = files[filename];
          var fileobj = JSON.parse(filedata);
          var content = encodeURIComponent(filedata);
          var modified = new Date(fileobj['timestamp']).toString();
          this.localService.saveFile(new File(new Date().toString(), modified , content, filename));
        }
        AppGeneral.deleteAllOldFiles(files).then(ok => console.log(ok));
    });
```


### Cloud Integration ###
-------------
* #### Login / Logout ####

Login and Logout is handled by a toggle button (*menu.ts*). 

	Toggle --(True)--> Login modal --> Enter email/password --> Click Login ----> doAction() -- cloud-service.ts --> auth()
	|														|			  	|
	|														|-> or Register-|
	|
	|--------(False)-> Logout -- cloud-service.ts --> logout()


Refer to [ionic-2-server](https://bitbucket.org/aspiringappsteam/ionic-2-server) repository for the back-end implementation.


### Add and Remove Logo ###
-------------
It is mandatory to add the [Camera](http://ionicframework.com/docs/v2/native/camera/) plugin for this feature to work.

	Confirm -(Remove Logo)-- AppGeneral.js --> removeLogo()
	|
	|
	|--(Add Logo)--> Confirm -> Photos--(options)--> sendLogoToServer(options) -- cloud-service.ts  --> putLogoURL()
						|						 |															|
						|						 |															|	
						|-----> Camera-(options)-|															|
														addLogo() <-- AppGeneral.js -- addLogoToApp() <-- menu.ts


Note: [app-data.ts](https://bitbucket.org/aspiringappsteam/ionic-2.0.0-release/) exports the **LOGO** variable which maps the coordinates to their sheetnames. Logo url is added in these coordinates using the `<img>` tag
```

export let LOGO = {
	"iPad": {
		"sheet1": "F4", "sheet2": "F4", "sheet3": "F4", "sheet4": "F4"
	},
	"iPhone":{
		"sheet1": "F5", "sheet2": "F7", "sheet3": "F8", "sheet4": null, "sheet5": null
	},
	"iPod":{
		"sheet1": "F5", "sheet2": "F7", "sheet3": "F8", "sheet4": null, "sheet5": null
	},
	"defualt":{
		"sheet1": "F4", "sheet2": "F4", "sheet3": "F4", "sheet4": "F4"
	}
};

```

### Save as Password Protected file ###
-------------
The existing save structure is modified to add an additional field *password* in the [File]() class.
```
	constructor(created: string, modified: string, content: string, name: string, password ?: string ){
		this.created = created;
		this.modified = modified;
		this.content = content;
		this.name = name;
		this.password = password;
	}
```
#### [menu.ts](https://bitbucket.org/aspiringappsteam/ionic-2.0.0-release/src/136b5d784dc6dd7c7e326f64223be74ccbe6d72a/src/pages/menu/menu.ts?at=master&fileviewer=file-view-default) ####

Click on Save as Password protected to save file.

	menu.ts --> saveAsPassword() --> Enter filename & password -- local-service.ts --> saveFile()

#### [home.ts](https://bitbucket.org/aspiringappsteam/ionic-2.0.0-release/src/136b5d784dc6dd7c7e326f64223be74ccbe6d72a/src/pages/home/home.ts?at=master&fileviewer=file-view-default) ####
The function `ionViewWillEnter()` is responsible for autosaving the file. Add an additional password field in the funtion `saveFile() ` to include the password of the file if present.

```javascript
let password = data.password;
this.localService.saveFile(new File(created, new Date().toString(), content, name, password));
```

#### [local-service.ts](https://bitbucket.org/aspiringappsteam/ionic-2.0.0-release/src/136b5d784dc6dd7c7e326f64223be74ccbe6d72a/src/providers/local-service.ts?at=master&fileviewer=file-view-default) ####
The function `getAllFiles()` returns the files along with their data in an array. Just add the password field as well.
```javascript
	if(!value.password){
		files.push({name: key, created: value.created, modified: new Date(value.modified).toLocaleString(), content: decodeURIComponent(value.content), password: false });
	}
	else{
		files.push({name: key, created: value.created, modified: new Date(value.modified).toLocaleString(), content: decodeURIComponent(value.content), password: value.password });
	}
```

#### [list.html](https://bitbucket.org/aspiringappsteam/ionic-2.0.0-release/src/136b5d784dc6dd7c7e326f64223be74ccbe6d72a/src/pages/list/list.html?at=master&fileviewer=file-view-default) ####
If the file is password protected, then it is preceded by an icon.
```
<ion-icon *ngIf="deviceFile.password" name="lock" item-left></ion-icon>
<ion-icon *ngIf="!deviceFile.password" name="ios-unlock-outline" item-left color="primary"></ion-icon>
```

#### [list.ts](https://bitbucket.org/aspiringappsteam/ionic-2.0.0-release/src/136b5d784dc6dd7c7e326f64223be74ccbe6d72a/src/pages/list/list.ts?at=master&fileviewer=file-view-default) ####
##### editFile() #####

The file which is password protected will only be made editable when the password entered is correct

	editFile() --> File is default -- AppGeneral.js --> viewFile()
	|
	|----> Other than default -- local-service.ts --> getPassword() ---> if Not Password Protected -- AppGeneral.js --> viewFile()
															|										|
												if Password protected 								|
															|										|
															|										|
													Enter password -----> If Password is correct----|
															|
															|
															Incorrect --> exit

##### deleteFile() #####

The file which is password protected can only be deleted if the password entered is correct
	
	deleteFile() -- local-service.ts --> getPassword() ---> if Not Password Protected -- local-service.ts --> deleteFile()
												|										|
									if Password protected 								|
												|										|
												|										|
										Enter password -----> If Password is correct----|
												|
												|
												Incorrect --> exit