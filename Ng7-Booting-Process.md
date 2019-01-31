# Booting Process
### Step 1. 
**main.ts:** The step entry point of every angular application is main.ts file. which perform the following task:

* import enableProdMode module.
* import plateformBrowserDynamic module.
* import AppModule module .
* import environment module.
* check application is working on production mode or development mode.
* kickstart the platformBrowserDynamic() method and .bootstrapModule(AppModule) with passing the AppModule as a parameter.

 **like as : platformBrowserDynamic().bootstrapModule(AppModule) :**

	* platformBrowserDynamic(): This method strat compiler and run the application on the client using the compiler.
        * bootstrapModule(AppModule): This method kickstart the app module.
[Main.ts File View](https://drive.google.com/file/d/1jHbviJG0pKMraf1VxPoLzBUX3HmmNu1P/view?usp=sharing)
### Step 2. : 
**App Module** : AppModule is the first entry module of our application
* import BrowserModule module.
* import NgModule module.
* import App Component  .
* include  @NgModule decorator.

[appModule.ts file view](https://drive.google.com/open?id=1G6UyDt_y1x6haitc-6OYRnlThFba4OQh)
        
	