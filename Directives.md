## CLI
`ng generate directive my-directive` or `ng g d my-directive`

## Custom directive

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

## Custom directive (improved with renderer)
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

## Custom structural directive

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

## ngSwitch directive

_component.html_
```
<div [ngSwitch]="value">
  <p *ngSwitchCase="5">Value equal 5</p>
  <p *ngSwitchCase="10">Value equal 10</p>
  <p *ngSwitchCase="15">Value equal 15</p>
  <p *ngSwitchDefault>Default value</p>
</div>
```
