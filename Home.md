# angular-cheatsheet

## Components

### CLI
`ng generate component <name>` or `ng g c <name>`
`ng g c <name> --spec=false`

### Decorator

### Local reference
component.html
```
<input type="text" #myRefInput>
<button (click)="onAdd(myRefInput)">Add</button>
```
component.ts
```
onAdd(nameInput:HTMLInputElement) {
  myName = nameInput.value;
}
```

### @ViewChild() (similar to Local reference)
component.html
```
<input type="text" #myRefInput>
<button (click)="onAdd()">Add</button>
```
component.ts
```
@ViewChild('myRefInput') nameInput: ElementRef;
onAdd() {
  myName = this.nameInput.nativeElement.value;
}
```

### Projecting content (ngContent)

Project content from the parent component to the child component

parent-component.html
```
<app-my-component>
    <p>html content here</p>
</app-my-component>
```

child-component.html
```
<div class="container">
    <ng-content></ng-content>
</div>
```

### View encapsulation
Tell the component whether encapsulate the CSS inside the component (None) or makes it available to the entire application (Emulated or Native)

```
@Component({
  [...]
  encapsulation: ViewEncapsulation.None //'Emulated'(default, use classes), 'Native'(use the shadow DOM)
})
```