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

## Route with parameters

_app.module.ts_
```
[...]
const appRoutes: Routes = [
  { path: 'users/:id/:name', component: UserComponent }
];
[...]
```

_user.component.html_
```
<p>User with ID {{ user.id }} loaded.</p>
<p>User name {{ user.name }}</p>

<a [routerLink]="['/users', 10, 'Anna']">load anna</a>
```

_user.component.ts_
```
import { Component, OnInit } from '@angular/core';
import {ActivatedRoute, Params} from "@angular/router";

@Component({
  selector: 'app-user',
  templateUrl: './user.component.html',
  styleUrls: ['./user.component.css']
})
export class UserComponent implements OnInit {
  user: {id: number, name: string};

  constructor(private route: ActivatedRoute) { }

  ngOnInit() {
    //Use only this if you are sure you will load a new component
    //As the current component won't be refreshed and changes not displayed
    this.user = {
      id: this.route.snapshot.params['id'],
      name: this.route.snapshot.params['name']
    };

    //Add this if you change route while staying on the same component.
    //This observe the data and reload the component
    this.route.params.subscribe(
      (params: Params) => {
        this.user.id = params['id'];
        this.user.name = params['name'];
      }
    );
  }
```