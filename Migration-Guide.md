## 3.4.2
This migration contains a major upgrade for Angular project. The angular version upgrade from v9 to v12. This upgrade include the PrimeNg.

### Breaking changes**

* Icon naming change:` ui-icon-xxx` is replaced by` pi pi-xxx` (_where xxx is the icon name_)
* The icon `filter-list` is replaced by the icon `filter`.
* The icon `chevron-down` is replaced by the icon `angle-down`.
* Float label : All input text components support floating labels by adding (.p-float-label) to wrapper class.
before
```typescript
      <span class="md-inputfield">
        <input formControlName="name" type="text" pInputText maxlength="64" style ="width:100%"/>
        <label><span class="bia-star-mandatory">*</span>{{ 'airport.name' | translate }}</label>
      </span>
```
after
```typescript
      <span class="p-float-label">
        <input formControlName="name" type="text" pInputText maxlength="64" />
        <label><span class="bia-star-mandatory">*</span>{{ 'airport.name' | translate }}</label>
      </span>
```

### Actions**
* Replace all `ui-icon`- by `pi pi-`

## 3.4.0

## 3.3.3


