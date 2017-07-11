# angular-cheatsheet

## Components

### CLI
`ng generate component <name>` or `ng g c <name>`
`ng g c <name> --spec=false`

### Parent > child communication (custom properties)

_parent-component.html_
```
<app-my-component [theName]="myName"></app-my-component>
```

_parent-component.ts_
```
myName: string = 'Brian';
```

_child-component.html_
```
<p>{{ theName }}</p> //Brian
```

_child-component.ts_
```
theName: string;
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