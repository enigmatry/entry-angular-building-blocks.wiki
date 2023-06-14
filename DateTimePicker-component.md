## Intro

Date-time picker component is a [custom formly field](https://formly.dev/docs/guide/custom-formly-field/) type created for [@angular-material-components/datetime-picker](https://h2qutc.github.io/angular-material-components)

## How to use

In your Angular project install the [@angular-material-components/datetime-picker](https://www.npmjs.com/package/@angular-material-components/datetime-picker). Make sure to choose the version corresponding to your Angular version.

```cmd
npm install --save  @angular-material-components/datetime-picker
```

Add ```FormlyDateTimePickerModule``` to modules whose components will be using the date-time-picker in their templates or shared formly extensions module and provide ```NgxMatDateAdapter``` and ```NGX_MAT_DATE_FORMATS```.

```typescript
import { FormlyDateTimePickerModule } from '@enigmatry/entry-form/date-time-picker';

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

