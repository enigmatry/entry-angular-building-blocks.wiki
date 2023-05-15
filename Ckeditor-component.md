## Intro

Ckeditor component is a [custom formly field](https://formly.dev/docs/guide/custom-formly-field/) type created for [ckeditor v5](https://ckeditor.com/ckeditor-5/)

## How to use

In your Angular project install one of the [CKEditor 5 predefined builds](https://ckeditor.com/docs/ckeditor5/latest/installation/getting-started/predefined-builds.html) or [create a custom one](https://ckeditor.com/docs/ckeditor5/latest/installation/frameworks/angular.html#using-a-custom-ckeditor-5-build).
 
This tutorial assumes that you picked [@ckeditor/ckeditor5-build-classic](https://www.npmjs.com/package/@ckeditor/ckeditor5-build-classic):

```cmd
npm install --save @ckeditor/ckeditor5-build-classic
```

Add ```FormlyCkeditorModule``` to modules whose components will be using the ckeditor component in their templates and provide ```ENTRY_CKEDITOR_OPTIONS```.

```typescript
import { ENTRY_CKEDITOR_OPTIONS, FormlyCkeditorModule } from '@enigmatry/entry-form';
import ClassicEditor from '@ckeditor/ckeditor5-build-classic';

@NgModule({
  declarations: [
    DemoComponent
  ],
  imports: [
    CommonModule,
    FormlyCkeditorModule
  ],
  providers: [
    {
      provide: ENTRY_CKEDITOR_OPTIONS,
      useValue: {
        build: ClassicEditor,
        config: {
          toolbar: ['bold', 'italic', 'bulletedList', 'numberedList', 'blockQuote', 'link']
        }
      }
    }]
})
export class DemoModule { }
```

## API reference

### Module
```typescript
import {FormlyCkeditorModule} from '@enigmatry/entry-form';
```

### Types
```typescript
const ENTRY_CKEDITOR_OPTIONS = new InjectionToken<EntryCkeditorOptions>('EntryCkeditorOptions');

interface EntryCkeditorOptions {
  build: CKEditor5.EditorConstructor;
  config?: CKEditor5.Config;
}
```

EntryCkeditorOptions 
| Name | Description |
| ----------- | ----------- |
| build: CKEditor5.EditorConstructor | [CKEditor 5 predefined builds](https://ckeditor.com/docs/ckeditor5/latest/installation/getting-started/predefined-builds.html) or [create a custom one](https://ckeditor.com/docs/ckeditor5/latest/installation/frameworks/angular.html#using-a-custom-ckeditor-5-build)|
| config?: CKEditor5.Config | [CKeditor 5 configuration](https://ckeditor.com/docs/ckeditor5/latest/installation/getting-started/configuration.html)|
