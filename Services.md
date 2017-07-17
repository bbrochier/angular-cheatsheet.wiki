
## Services

### Basic service

_logging.service.ts_
```
export class LoggingService {
  logStatusChange(status: string) {
    console.log('A server status changed, new status: ' + status);
  }
}
```

_component.ts_
```
[...]
import { LoggingService } from '../logging.service';

@Component({
  [...]
  providers: [LoggingService]
})
export class AccountComponent {
  constructor(private logService: LoggingService) {}
  onSetTo(status: string) {
    this.logService.logStatusChange(status);
  }
}
```

### Data Service
The data service is usually instantiated in the highest component in the hierarchy and flows down. Means, in the child component you shouldn't add it as a provider. If you want your service available everywhere, instantiate it in the app.module.ts

_accounts.service.ts_
```
export class AccountsService {
  accounts = [
    {
      name: 'Master Account',
      status: 'active'
    },
    {
      name: 'Testaccount',
      status: 'inactive'
    },
    {
      name: 'Hidden Account',
      status: 'unknown'
    }
  ];

  addAccount(name: string, status: string) {
    this.accounts.push({name: name, status: status});
  }

  updateAccount(id: number, status: string) {
    this.accounts[id].status = status;
  }
}
```

_app.module.ts_
```
[...]
import { AccountsService } from './accounts.service';

@NgModule({
 [...]
  providers: [
    AccountsService
  ]
})
[...]

```

_app.component.ts_
```
import {Component, OnInit} from '@angular/core';
import { AccountsService } from './accounts.service';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html'
  //no call of AccountService in providers since it's in the app.module.ts
})
export class AppComponent implements OnInit {
  accounts: {name: string, status: string}[] = [];
  constructor(private accountsService: AccountsService) {}

  ngOnInit () {
    this.accounts = this.accountsService.accounts;
  }
}

```

_child.component.ts_
```
import { Component } from '@angular/core';
import { LoggingService } from '../logging.service';
import { AccountsService } from '../accounts.service';

@Component({
  selector: 'app-new-account',
  templateUrl: './new-account.component.html',
  providers: [LoggingService] //AccountsService is not called but in app.module.ts
})
export class NewAccountComponent {

  constructor(private logService: LoggingService, private accountsService: AccountsService) {}

  onCreateAccount(accountName: string, accountStatus: string) {
    this.accountsService.addAccount(accountName, accountStatus);
    this.logService.logStatusChange(status);
  }
}

```

### Service in a service injection
In this exemple we want to use (inject) LoggingService in AccountsService

_app.module.ts_
```
[...]
import { AccountsService } from './accounts.service';
import { LoggingService } from './logging.service';

@NgModule({
 [...]
  providers: [
    AccountsService,
    LoggingService
  ]
})
[...]

```

_accounts.service.ts_
```
import {Injectable} from "@angular/core";
import {LoggingService} from "./logging.service";

@Injectable()
export class AccountsService {
  accounts = [
    {
      name: 'Master Account',
      status: 'active'
    },
    {
      name: 'Testaccount',
      status: 'inactive'
    },
    {
      name: 'Hidden Account',
      status: 'unknown'
    }
  ];

  constructor(private loggingService: LoggingService) {}

  addAccount(name: string, status: string) {
    this.accounts.push({name: name, status: status});
    this.loggingService.logStatusChange(status);
  }

  updateAccount(id: number, status: string) {
    this.accounts[id].status = status;
    this.loggingService.logStatusChange(status);
  }
}
```