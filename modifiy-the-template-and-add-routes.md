### 1. modifiy the template
### 2. create view components
`ng generate component componentName`  selector is `<app-componentName></app-componentName>`
nav content footer home employees positions
### 3. generate routes
`src/app/app-routing.modules.ts`               add paths to different components\
`src/app/content/content.component.html`       add `<router-outlet></router-outlet>`
### 4. modify view components
to highlight the navigation bar to match the current "route" the user is currently on. For Angular's Component router, use a simple
directive: `routerLinkActive`. 
