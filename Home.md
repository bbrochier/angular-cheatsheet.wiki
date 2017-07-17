# angular-cheatsheet

## Components

### CLI
`ng generate component <name>` or `ng g c <name>`
`ng g c <name> --spec false`

### ngClass
_component.html_
```
<p [ngClass]="{myClass: myVar !== 0}">
```

### If/else
_component.html_
```
<app-child-comp *ngIf="myVar == true; else myRef"></app-child-comp>
<ng-template #myRef>
  <p>Lorem ipsum dolores !</p>
</ng-template>
```

### Child > parent communication (custom events)

_child-component.html_
```
 <button (click)="onAddName('Flash Gordon')">Add name</button>
```

_child-component.ts_
```
@Output() nameAdded = new EventEmitter<string>();
//if object emitted: <{name: string, color: string}>
//if nothing to emit: <void>

onAddName(name:string) {
  this.nameAdded.emit(name); //if object: ({name: string, color: string})
}
```

_parent-component.html_
```
<app-my-component (nameAdded)="onNameAdded($event)"></app-my-component>
```

_parent-component.ts_
```
theName: string;

onNameAdded(theName) {
  console.log(theName + 'was added!');
}
```


### Parent > child communication (custom properties & alias)

_parent-component.ts_
```
myName: string = 'Clark Kent';
myAliasName: string = 'Superman';
```

_parent-component.html_
```
<app-my-component [theName]="myName" [theAliasName]="myAliasName"></app-my-component>
```

_child-component.ts_
```
@Input() theName: string;
@Input('theAliasName') theRealName: string;
```

_child-component.html_
```
<p>{{ theName }}</p> //Clark Kent
<p>{{ theRealName }}</p> //Superman
```

### Local reference

_component.html_
```
<input type="text" #myRefInput>
<button (click)="onAdd(myRefInput)">Add</button>
```

_component.ts_
```
onAdd(nameInput:HTMLInputElement) {
  myName = nameInput.value;
}
```

### @ViewChild() (similar to Local reference)

_component.html_
```
<input type="text" #myRefInput>
<button (click)="onAdd()">Add</button>
```

_component.ts_
```
@ViewChild('myRefInput') nameInput: ElementRef;
onAdd() {
  myName = this.nameInput.nativeElement.value;
}
```

### Projecting content (ngContent)

Project content from the parent component to the child component

_parent-component.html_
```
<app-my-component>
    <p>html content here</p>
</app-my-component>
```

_child-component.html_
```
<div class="container">
    <ng-content></ng-content>
</div>
```

### View encapsulation

Tell the component whether encapsulate the CSS inside the component (None) or makes it available to the entire application (Emulated or Native)

_component.ts_
```
@Component({
  [...]
  encapsulation: ViewEncapsulation.None //'Emulated'(default, use classes), 'Native'(use the shadow DOM)
})
```

## Directives

### CLI
`ng generate directive my-directive` or `ng g d my-directive`

### Custom directive

_component.html_
```
<p appBasicHighlight>content here</p>
```

_my-directive.directive.ts_
```
import { Directive, OnInit, ElementRef } from '@angular/core';

@Directive({
  selector: '[appBasicHighlight]'
})
export class BasicHighlightDirective implements OnInit {
  constructor(private elementRef: ElementRef) {}

  ngOnInit() {
    this.elementRef.nativeElement.style.backgroundColor = 'green';
  }
}
```

_app.module.ts_
```
[...]
import { BasicHighlightDirective } from './my-directives/my-directive.directive';

@NgModule({
  declarations: [
    AppComponent,
    BasicHighlightDirective
  ]
[...]
```

### Custom directive (improved with renderer)
More about renderer: https://angular.io/api/core/Renderer2

_my-directive.directive.ts_
```
import { Directive, OnInit, ElementRef, Renderer2 } from '@angular/core';

@Directive({
  selector: '[appBasicHighlight]'
})
export class BasicHighlightDirective {

  constructor(private elRef: ElementRef, private renderer: Renderer2) { }

  ngOnInit() {
    this.renderer.setStyle(this.elRef.nativeElement, 'background-color', 'blue');
  }
}
```

### Custom directive Events (HostListener)
_my-directive.directive.ts_
```
import { Directive, Renderer2, OnInit, ElementRef, HostListener } from '@angular/core';

@Directive({
  selector: '[appBetterHighlight]'
})
export class BetterHighlightDirective {

  constructor(private elRef: ElementRef, private renderer: Renderer2) { }

  ngOnInit() { }

  @HostListener('mouseenter') mouseover(eventData: Event) {
    this.renderer.setStyle(this.elRef.nativeElement, 'background-color', 'blue');
  }

  @HostListener('mouseleave') mouseleave(eventData: Event) {
    this.renderer.setStyle(this.elRef.nativeElement, 'background-color', 'transparent');
  }
}
```

### Custom directive HostBinding

_my-directive.directive.ts_
```
import { Directive, HostListener, HostBinding } from '@angular/core';

@Directive({
  selector: '[appBetterHighlight]'
})
export class BetterHighlightDirective {
  @HostBinding('style.backgroundColor') backgroundColor: string = 'transparent';

  constructor() { }

  @HostListener('mouseenter') mouseover(eventData: Event) {
    this.backgroundColor = 'blue';
  }

  @HostListener('mouseleave') mouseleave(eventData: Event) {
    this.backgroundColor = 'transparent';
  }
}
```

### Custom directive Binding

_component.html_
```
<p appBetterHighlight="red" [defaultColor]="'green'">content here</p>
// [appBetterHighlight]="'red'" defaultColor="green" works too !
```

_my-directive.directive.ts_
```
import { Directive, OnInit, Input, HostListener, HostBinding } from '@angular/core';

@Directive({
  selector: '[appBetterHighlight]'
})
export class BetterHighlightDirective implements OnInit {
  @Input() defaultColor: string;
  @Input('appBetterHighlight') highlightColor: string;
  @HostBinding('style.backgroundColor') backgroundColor: string = this.defaultColor;

  constructor() {}

  ngOnInit() {
    this.backgroundColor = this.defaultColor;
  }

  @HostListener('mouseenter') mouseover(eventData: Event) {
    this.backgroundColor = this.highlightColor;
  }

  @HostListener('mouseleave') mouseleave(eventData: Event) {
    this.backgroundColor = this.defaultColor;
  }
}
```

### Custom structural directive

_component.html_
```
<p *appUnless="myVariable">Show if myVariable is false</p>
```

_my-directive.directive.ts_
```
import { Directive, Input, TemplateRef, ViewContainerRef } from '@angular/core';

@Directive({
  selector: '[appUnless]'
})
export class UnlessDirective {
  @Input() set appUnless(condition: boolean) {
    if (!condition) {
      this.vcRef.createEmbeddedView(this.templateRef);
    } else {
      this.vcRef.clear();
    }
  }

  constructor(private templateRef: TemplateRef<any>, private vcRef: ViewContainerRef) { }

}
```

### ngSwitch directive

_component.html_
```
<div [ngSwitch]="value">
  <p *ngSwitchCase="5">Value equal 5</p>
  <p *ngSwitchCase="10">Value equal 10</p>
  <p *ngSwitchCase="15">Value equal 15</p>
  <p *ngSwitchDefault>Default value</p>
</div>
```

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