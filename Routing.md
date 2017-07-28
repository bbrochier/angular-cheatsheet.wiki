## Basic routing

_app.module.ts_
```
import { Routes, RouterModule } from '@angular/router';
[...]

const appRoutes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'users', component: UsersComponent },
  { path: 'servers', component: ServersComponent }
]

@NgModule({
  [...]
  imports: [
    [...]
    RouterModule.forRoot(appRoutes)
  ],
  [...]
})
[...]

```

_app.component.html_
```
<div class="container">
  <div class="row">
    <div class="col-xs-12 col-sm-10 col-md-8 col-sm-offset-1 col-md-offset-2">
      <router-outlet></router-outlet>
    </div>
  </div>
</div>
```

## Links

`routerLinkActive="myActiveClass"` : add class to active link

`[routerLinkActiveOptions]="{exact: true}` : add class only if the route match exactly

_app.component.html_
```
<div class="container">
  <div class="row">
    <div class="col-xs-12 col-sm-10 col-md-8 col-sm-offset-1 col-md-offset-2">
      <ul class="nav nav-tabs">
        <li role="presentation" routerLinkActive="myActiveClass" [routerLinkActiveOptions]="{exact: true}">
          <a routerLink="/">Home</a>
        </li>
        <li role="presentation" routerLinkActive="active">
          <a  routerLink="/servers">Servers</a>
        </li>
        <li role="presentation" routerLinkActive="active">
          <a  [routerLink]="['/users']">Users</a>
        </li>
      </ul>
    </div>
  </div>
  <div class="row">
    <div class="col-xs-12 col-sm-10 col-md-8 col-sm-offset-1 col-md-offset-2">
      <router-outlet></router-outlet>
    </div>
  </div>
</div>
```