## Intro

Date-time picker component is a [custom formly field](https://formly.dev/docs/guide/custom-formly-field/) type created for [@angular-material-components/datetime-picker](https://h2qutc.github.io/angular-material-components/datetimepicker)

## How to use

Install or update the @enigmatry/entry-form package

```cmd
npm install --save @enigmatry/entry-form
```

Add ```FormlyDateTimePickerModule``` to modules whose components will be using the date-time-picker in their templates or shared module and provide ```NgxMatDateAdapter``` and ```NGX_MAT_DATE_FORMATS```.

```typescript
import { FormlyDateTimePickerModule } from '@enigmatry/entry-form';

@NgModule({
  declarations: [
    DemoComponent
  ],
  imports: [
    CommonModule,
    FormlyDateTimePickerModule 
  ],
  providers: [
    {
      provide: NgxMatDateAdapter,
      useClass: NgxMatDateFnsAdapter,
      deps: [MAT_DATE_LOCALE]
    },
    {
      provide: NGX_MAT_DATE_FORMATS,
      useValue: DATE_TIME_FORMATS
    }
  ]
})
export class DemoModule { }
```

## API reference

### Module
```typescript
import {FormlyDateTimePickerModule} from '@enigmatry/entry-form';
```

### Types
```typescript
```

