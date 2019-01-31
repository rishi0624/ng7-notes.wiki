# angular Bootstrap Process and the required module.


### Module Detail:
> https://blog.angularindepth.com/setting-up-angular-from-scratch-1f518c65d8ab

**1. @angular/common:** Provides the commonly needed services, pipes, and directives such as ngIf and ngFor etc..

**2. @angular/platform-browser :** Contains the functionality to bootstrap the application in a browser. Basically it includes everything DOM and browser related, especially the pieces that help render into the DOM. This package also includes the bootstrapStatic() method for bootstrapping applications for production builds that pre-compile templates offline.

**3. @angular/platform-browser-dynamic :** This Package or module contain some provider and bootstrap method to compile and run the application on the client using the compiler. 

**JIT:** Just-in-Time (JIT), which compiles your app in the browser at runtime.
**AOT:** Ahead-of-Time (AOT), which compiles your app at build time.

**NOte :** JIT compilation is the default when you run the ng build or ng serve 


**4. @angular/compiler :** It reads application templates and convert them to code that makes the application run and render. Typically you don’t interact with the compiler directly; rather, you use it indirectly via platform-browser-dynamic or the offline template compiler.

**5. @angular/core :** Every angular application need this package. It included all metadata decorators, Component, Directive, dependency injection, and the component life-cycle hooks. It contain core functionality of component view and change detection.

**6. @angular/forms :** This package provide funcitionally for both template-driven and reactive forms.

**7. @angular/router :** The router module provide the funcitonally to navigate the application when browser URl changed.


# Booting Process:
**Step 1.** The entry point of every angular application is main.ts file. which perform following task:

	1.1: import enableProdMode module.
	1.2: import plateformBrowserDynamic module.
	1.3: import AppModule module .
	1.4: import environment module.
	1.5: check application is working on production mode or development mode.
	1.6: kickstart the platformBrowserDynamic() method and .bootstrapModule(AppModule) with passing the AppModule as a parameter.
			like as : platformBrowserDynamic().bootstrapModule(AppModule) : 

		1.6.1: platformBrowserDynamic(): This method strat compiler and run the application on the client using the compiler. 
		1.6.2: .bootstrapModule(AppModule): This method kickstart the app module.
**Step 2.** App Module : AppModule is the first entry module of our application.
	2.1: import BrowserModule module.
	2.2: import NgModule module.
	2.3: import App Component  .
	2.4: include  @NgModule decorator.
			 
`import { BrowserModule } from '@angular/platform-browser';`
`import { NgModule } from '@angular/core';`
`import { FormsModule } from '@angular/forms';`

`import { AppRoutingModule } from './app-routing.module';`
`import { AppComponent } from './app.component';`

`@NgModule({`
  `declarations: [`
    `AppComponent`
  `],`
  `imports: [`
    `BrowserModule,`
    `AppRoutingModule,`
    `FormsModule`
  `],`
  `providers: [],`
  `bootstrap: [AppComponent]`
`})`
`export class AppModule { }`

	
	
3. NgModule: This module configure the injector and the complier and help organize related thing. NgModule is a class marked as @NgModule. It contain need array which is used to kickstart the app or component and impoert external module to achive the funcitionally. 
	Like as: @NgModule({
						declarations: [AppComponent], // This array used to register particular component with this module
						imports: [BrowserModule],  // This array used to register other module to achive the funcitionly.
						providers: [], // this array is used to register the service, directives and pipes which is 
										avaliable  application wide.
						bootstrap: [AppComponent]   // this array Kickstart the App Component. and tell the module which component is called now.
					})
4. Package.JSON: This file hold all the dependency of application for development and production server and script command information which is excuted on CLI.
{
  "name": "ng7-learning",
  "version": "0.0.0",
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "build": "ng build",
    "test": "ng test",
    "lint": "ng lint",
    "e2e": "ng e2e"
  },
  "private": true,
  "dependencies": {
    "@angular/animations": "~7.2.0",
    "@angular/common": "~7.2.0",
    "@angular/compiler": "~7.2.0",
    "@angular/core": "~7.2.0",
    "@angular/forms": "~7.2.0",
    "@angular/platform-browser": "~7.2.0",
    "@angular/platform-browser-dynamic": "~7.2.0",
    "@angular/router": "~7.2.0",
    "core-js": "^2.5.4",
    "rxjs": "~6.3.3",
    "tslib": "^1.9.0",
    "zone.js": "~0.8.26"
  },
  "devDependencies": {
    "@angular-devkit/build-angular": "~0.12.0",
    "@angular/cli": "~7.2.3",
    "@angular/compiler-cli": "~7.2.0",
    "@angular/language-service": "~7.2.0",
    "@types/node": "~8.9.4",
    "@types/jasmine": "~2.8.8",
    "@types/jasminewd2": "~2.0.3",
    "codelyzer": "~4.5.0",
    "jasmine-core": "~2.99.1",
    "jasmine-spec-reporter": "~4.2.1",
    "karma": "~3.1.1",
    "karma-chrome-launcher": "~2.2.0",
    "karma-coverage-istanbul-reporter": "~2.0.1",
    "karma-jasmine": "~1.1.2",
    "karma-jasmine-html-reporter": "^0.2.2",
    "protractor": "~5.4.0",
    "ts-node": "~7.0.0",
    "tslint": "~5.11.0",
    "typescript": "~3.2.2"
  }
}

5. e2e folder: This folder contain end to end testing configuration file.
6. angular.json : This file contain following information:
	6.1 hold the schema.json file path
	6.2 Application architect related information.
	6.3 configurations file related information
	6.4 test Tools related file path information
	6.5 define source root file path.

7. JSON Schema is a tool that allows us to annotate and validate the structure of JSON data. 	
	
	
	{
  "$schema": "./node_modules/@angular/cli/lib/config/schema.json",
  "version": 1,
  "newProjectRoot": "projects",
  "projects": {
    "ng7Learning": {
      "root": "",
      "sourceRoot": "src",
      "projectType": "application",
      "prefix": "app",
      "schematics": {
        "@schematics/angular:component": {
          "style": "scss"
        }
      },
      "architect": {
        "build": {
          "builder": "@angular-devkit/build-angular:browser",
          "options": {
            "outputPath": "dist/ng7Learning",
            "index": "src/index.html",
            "main": "src/main.ts",
            "polyfills": "src/polyfills.ts",
            "tsConfig": "src/tsconfig.app.json",
            "assets": [
              "src/favicon.ico",
              "src/assets"
            ],
            "styles": [
              "src/styles.scss"
            ],
            "scripts": []
          },
          "configurations": {
            "production": {
              "fileReplacements": [
                {
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.prod.ts"
                }
              ],
              "optimization": true,
              "outputHashing": "all",
              "sourceMap": false,
              "extractCss": true,
              "namedChunks": false,
              "aot": true,
              "extractLicenses": true,
              "vendorChunk": false,
              "buildOptimizer": true,
              "budgets": [
                {
                  "type": "initial",
                  "maximumWarning": "2mb",
                  "maximumError": "5mb"
                }
              ]
            }
          }
        },
        "serve": {
          "builder": "@angular-devkit/build-angular:dev-server",
          "options": {
            "browserTarget": "ng7Learning:build"
          },
          "configurations": {
            "production": {
              "browserTarget": "ng7Learning:build:production"
            }
          }
        },
        "extract-i18n": {
          "builder": "@angular-devkit/build-angular:extract-i18n",
          "options": {
            "browserTarget": "ng7Learning:build"
          }
        },
        "test": {
          "builder": "@angular-devkit/build-angular:karma",
          "options": {
            "main": "src/test.ts",
            "polyfills": "src/polyfills.ts",
            "tsConfig": "src/tsconfig.spec.json",
            "karmaConfig": "src/karma.conf.js",
            "styles": [
              "src/styles.scss"
            ],
            "scripts": [],
            "assets": [
              "src/favicon.ico",
              "src/assets"
            ]
          }
        },
        "lint": {
          "builder": "@angular-devkit/build-angular:tslint",
          "options": {
            "tsConfig": [
              "src/tsconfig.app.json",
              "src/tsconfig.spec.json"
            ],
            "exclude": [
              "**/node_modules/**"
            ]
          }
        }
      }
    },
    "ng7Learning-e2e": {
      "root": "e2e/",
      "projectType": "application",
      "prefix": "",
      "architect": {
        "e2e": {
          "builder": "@angular-devkit/build-angular:protractor",
          "options": {
            "protractorConfig": "e2e/protractor.conf.js",
            "devServerTarget": "ng7Learning:serve"
          },
          "configurations": {
            "production": {
              "devServerTarget": "ng7Learning:serve:production"
            }
          }
        },
        "lint": {
          "builder": "@angular-devkit/build-angular:tslint",
          "options": {
            "tsConfig": "e2e/tsconfig.e2e.json",
            "exclude": [
              "**/node_modules/**"
            ]
          }
        }
      }
    }
  },
  "defaultProject": "ng7Learning"
}
	
	
	
	
	
	

