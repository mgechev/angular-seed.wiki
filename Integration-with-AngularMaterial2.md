# Quick guide to integrating [Angular Material](https://material.angular.io)

An example can be found [here](https://github.com/Karasuni/angular-seed/commit/9993e924b909ec377cc1b59305bf697e83b38361).

#### 1. Add the NPM packages.
```
npm install --save @angular/material @angular/cdk
```
#### 2. Add pre-built material theme to be injected/bundled in project.config.ts.
```
    this.NPM_DEPENDENCIES = [
      ...this.NPM_DEPENDENCIES,
      /* Select a pre-built Material theme */
         {src: '@angular/material/prebuilt-themes/indigo-pink.css', inject: true}
    ];
```
#### 3. Add Material configuration to SystemJS in project.config.ts.
```
    let additionalPackages: ExtendPackages[] = [
      {
        name:'@angular/material',
        path:'node_modules/@angular/material/bundles/material.umd.js',
        packageMeta:{
          defaultExtension: 'js'
        }
      },
      {
        name: '@angular/cdk',
        path: 'node_modules/@angular/cdk/bundles/cdk.umd.js'
      }
    ];

    this.addPackagesBundles(additionalPackages);
```

#### Example usage of a Material Component
- Add `import { MdToolbarModule } from '@angular/material';` in `about.module.ts`
- Add `MdToolbarModule` to NgModule imports in `about.module.ts`
- Add HTML element: `<md-toolbar color="primary">My App</md-toolbar>` in `about.html`
- Fix tests: add `MaterialModule` to imports of `TestBed.configureTestingModule` in `about.component.spec.ts`
