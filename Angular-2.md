http://go.codeschool.com/angular2start

app/main.ts
import { bootstrap } from '@angular/platform-browser-dynamic';
import { Component } from 'Angular/core';

// component decorator
@Component({
    selector: 'my-app',
    template: `<h1>{{title}}</h1>`
})
class AppComponent {
    title = 'Ultra Racing';
    carPart: {
        "id": 1,
    };
    totalCarParts() {
        let sum = 0;
        for (let carPart of this.carParts) {
            sum += carPart.inStock;
        }
        return sum;
    }
}

bootstrap(AppComponent)

// Structural directives

`<li *ngFor="let carPart of carParts">
    <h2>{{carPart.name}}</h2>
    <p *ngIf="carPart.inStock > 0">{{carPart.inStock}} in Stock</p>
</li>`

// Pipes & Methods
search for "pipes" in docs
currency:'EUR':true // notice params
json help with debug

// spllit tpls
main.ts
app.component.ts
car-parts.component.ts


main.ts
import { bootstrap } from '@angular/platform-browser-dynamic';
import { AppComponent } from './app.component';

bootstrap(AppComponent)

app.component.ts
import { Component } from '@angular/core';
import { CarPartsComponent } from './car-parts.component'

@Component({
    selector: 'my-app',
    template: `<h1>{{title}}<h1>
    <car-parts></car-parts>`,
    directives: [CarPartsComponent]
})
export class AppComponent {
    title = 'Ultra Racing';
}

car-parts.component.ts
import { Component } from '@angular/core';

@Component({
    selector: 'car-parts',
    template: `
    <p class="description"></p>`,
    styles: [`
        .description {
            color: #444;
        }
    `]
})
export class CarPartsComponent {
    carParts = [...];
}

car-parts.component.html
<p class="description"></p>

car-parts.component.css
.descriptiojn {
    color: #444;
}

car-parts.component.ts
@Component({
    selector: 'car-parts',
    templateUrl: 'app/car-part.component.html',
    styleUrls: ['app/car-parts.component.css']
})

// models
car-part.ts
export class CarPart {
    id: number;
    name: string;
    description: string;
}

car-parts.component.ts
import { CarPart } from './car-part';

export class CarPartsComponent {
    carParts: CarPart[] = [{
    ...
    }, {...}]
}

mocks.ts
import { CarPart } from './car-part';

export const CARPARTS: CarPart[] = [{
    "id": 1
}, {...}]

car-parts.component.ts
import { CARPARTS } from './mocks'

export class CarPartsComponent {
    carParts: CarPart[];
    ngOnInit() {  // special method
        this.carParts = CARPARTS;
    }
}

// Propery binding
bind model property directly to DOM
<img [src]="carPart.image">
<button [disabled]="isActive"></button>

// binding a class
<li clas="card" *ngFor="let carPart of carParts" [class.featured]="carPart.featured">

// Event binding
<button class="increase" (click)="upQant(carPart)">+</button>
- submit
- mouseover
- keydown
- focus
 -blur

// sending event
(keydown)="showKey($event)"

// two way - two cups
[(ngModel)]="car.quantity"

// services
racing-data.service.ts
import { CARPARTS } from './mocks';
import { Injectable } from '@angular/core'

@Injectable()
export class RacingDataService {
    getCarParts() {
        return CARPARTS;
    }
}

app.component.ts
@Component({
    providers: [RacingDataService]
})

car-parts.component.ts
import { RacingDataService } from './racing-data.service'

export class CarPartsComponent {
    carParts: CarPart[];
    ...;
    constructor(private racingDataService: RacingDataService) { };
    ngOnInit() {
        this.carParts = this.racingDataService.getCarParts();
    }
}

// HTTP
import { HTTP_PROVIDERS } from '@angular/http';

racing-data.service.ts
import { Http } from '@angular/http';
import 'rxjs/add/operator/map'

@Injectable()
export class RacingDataService {
    constructor(private http: Http) { }
    getCarParts() {
        return this.http.get('app/car-parts.json')
            .map(response => <CarPart[]>response.json().data);
    }
}