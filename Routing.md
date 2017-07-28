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
    <div class="col-xs-12">
      <router-outlet></router-outlet> //Recoit le component defini dans la route
    </div>
  </div>
</div>
```

## Links navigation

`routerLinkActive="myActiveClass"` : add class to active link

`[routerLinkActiveOptions]="{exact: true}` : add class only if the route match exactly

_app.component.html_
```
<ul class="nav nav-tabs">
  <li routerLinkActive="myActiveClass" [routerLinkActiveOptions]="{exact: true}">
    <a routerLink="/">Home</a>
  </li>
  <li routerLinkActive="active">
    <a  routerLink="/servers">Servers</a>
  </li>
  <li routerLinkActive="active">
    <a  [routerLink]="['/users']">Users</a>
  </li>
</ul>

<router-outlet></router-outlet>
```

## Programmed navigation

_app.component.ts_
```
import { Component } from '@angular/core';
import { Router } from '@angular/router';

@Component({
  selector: 'app-home',
  templateUrl: './home.component.html'
})
export class HomeComponent {

  constructor(private myRouter: Router) { }

  onLoadServers() {
    //complex calculation
    this.myRouter.navigate(['/servers']);
  }

}
```