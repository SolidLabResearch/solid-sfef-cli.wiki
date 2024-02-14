# Angular Form examples

The files **FormExample** is intended to show/test the options available in pre-defined Angular Basic components:

- BasicButton/BasicButton.component.html
- BasicButton/BasicButton.component.ts
- BasicFieldset/BasicFieldset.component.html
- BasicFieldset/BasicFieldset.component.ts
- BasicInput/BasicInput.component.html
- BasicInput/BasicInput.component.ts
- BasicSelect/BasicSelect.component.html
- BasicSelect/BasicSelect.component.ts
- BasicTextarea/BasicTextarea.component.html
- BasicTextarea/BasicTextarea.component.ts


As previously commented all possible attributes an interdependencies are taking in account.

e.g. for **BasicInput**:

for the `<input>` element, we are considering following attributes :

_`type`, `id`, `name`, `accept`, `alt`, `autocomplete`, `capture`, `checked`, `dirname`, `disabled`, `form`, `formaction`, `formenctype`, `formmethod`, `formvalidate`, `formtarget`, `height`, `list`, `max`, `maxlength`, `min`, `minlength`, `multiple`, `pattern`, `placeholder`, `popovertarget`, `popovertargetaction`, `readonly`, `required`, `size`, `src`, `step`, `value`_ and  _`width`_, along with some CSS classes.

On the wrapper element (around the `<label>` and `<input>`) it's possible to add one or more CSS classes (_inputWrapperClass_).

Related to the `<label>`, there's again an option to add one or more CSS classes to it (_inputLabelClass_)
The possibility to add additional information (floating, second line, hover,..) is also available, along with one or more CSS classes (_inputAdditionalInfo_ and _inputLabelInfoClass_).

```html
    <app-basic-input
        inputId="Id001"
        inputName="Id001"
        inputWrapperClass="wrapper-custom-css"
        inputLabel="Name"
        inputLabelClass="label-custom-css"
        inputLabelInfoClass="add-label-custom-css-1"
        inputAdditionalInfo="Please, type your name as written on your ID card"
        inputClass="my-css-class"
        inputForm="{{ formId }}"
        inputPlaceholder="enter your Name"
        inputRequired="true"
    ></app-basic-input>
```

which translates to following html markup:

```html
<div _ngcontent-ng-c3906567414="" class="basic-input wrapper-custom-css">
    <div _ngcontent-ng-c3906567414="" v-else="" class="label-custom-css">
        <label _ngcontent-ng-c3906567414="" for="Id001">
            Name
        </label>
        <span _ngcontent-ng-c3906567414="" class="add-label-custom-css-1" id="Id001-info">
            Please, type your name as written on your ID card
        </span>
    </div>
    <input _ngcontent-ng-c3906567414="" class="my-css-class ng-untouched ng-pristine ng-valid" type="text" id="Id001" ng-reflect-is-disabled="false" ng-reflect-model="" name="Id001" form="myFormId" placeholder="enter your Name" required="true" aria-describedby="Id001-info">
</div>
```