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

_app.componenet.html_
```
<div class="container">
  <div class="row">
    <div class="col-xs-12 col-sm-10 col-md-8 col-sm-offset-1 col-md-offset-2">
      <router-outlet></router-outlet>
    </div>
  </div>
</div>
```