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

## FormExample.component.html code

```html
<form id="{{ formId }}">
    <app-basic-input
        inputType="text"
        inputId="gender-0-2"
        inputName="gender-0-2"
        inputForm="person"
        inputWrapperClass=""
        inputClass=""
        inputLabel="Gender"
        inputLabelClass="input-label "
        inputListId="list-gender-0-2"
        inputListOptions='[{"label":"Female","value":"female"},{"label":"Male","value":"male"}]'
    ></app-basic-input>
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
    <app-basic-input
        inputId="Id002"
        inputName="Id002"
        inputWrapperClass="wrapper-custom-css"
        inputLabel="Surname"
        inputLabelClass="label-custom-css"
        inputLabelInfoClass="add-label-custom-css-1"
        inputAdditionalInfo="Please, type your surname as written on your ID card"
        inputClass="my-css-class"
        inputForm="{{ formId }}"
        inputDisabled="true"
        inputPlaceholder="enter your Surname"
    ></app-basic-input>
    <app-basic-input
        inputId="Id003"
        inputName="Id003"
        inputType="number"
        inputWrapperClass="wrapper-custom-css"
        inputLabel="Age"
        inputLabelClass="label-custom-css label-custom-css-var"
        inputLabelInfoClass="add-label-custom-css-1"
        inputAdditionalInfo="Please, type your age on years"
        inputClass="my-css-class"
        inputForm="{{ formId }}"
    ></app-basic-input>
    <app-basic-input
        inputId="Id004"
        inputName="Id004"
        inputType="date"
        inputWrapperClass="wrapper-custom-css"
        inputLabel="Birthday"
        inputLabelClass="label-custom-css"
        inputClass="my-css-class"
        inputForm="{{ formId }}"
    ></app-basic-input>
    <app-basic-input
        inputId="Id005"
        inputName="Id005"
        inputType="email"
        inputWrapperClass="wrapper-custom-css"
        inputLabel="Email"
        inputLabelClass="label-custom-css label-custom-css-var"
        inputLabelInfoClass="add-label-custom-css-1"
        inputAdditionalInfo="Add your electronic address"
        inputClass="my-css-class"
        inputForm="{{ formId }}"
        inputRequired="true"
    ></app-basic-input>
    <app-basic-input
        inputId="Id006"
        inputName="Id006"
        inputType="checkbox"
        inputWrapperClass="wrapper-custom-css"
        inputLabel="Are you sleep?"
        inputLabelClass="label-custom-css label-custom-css-var"
        inputLabelInfoClass="add-label-custom-css-1"
        inputAdditionalInfo="Do you agree with this sentences?"
        inputClass="my-css-class"
        inputForm="{{ formId }}"
    ></app-basic-input>
    <app-basic-input
        inputId="Id007"
        inputName="Id007"
        inputType="checkbox"
        inputWrapperClass="wrapper-custom-css"
        inputLabel="Do you like it?"
        inputLabelClass="label-custom-css label-custom-css-var"
        inputLabelInfoClass="add-label-custom-css-1"
        inputAdditionalInfo="Do you agree with this sentences?"
        inputClass="my-css-class"
        inputForm="{{ formId }}"
        inputChecked
    ></app-basic-input>
    <app-basic-input
        inputId="Id008"
        inputName="Id008"
        inputType="image"
        inputWrapperClass="wrapper-custom-css"
        inputLabel="Button type image"
        inputLabelClass="label-custom-css label-custom-css-var"
        inputLabelInfoClass="add-label-custom-css-1"
        inputAdditionalInfo="The image is 150x300px, but it's wider due to flex styling"
        inputClass="my-css-class"
        inputForm="{{ formId }}"
        inputAlt="alt text for image"
        inputSrc="https://cdn.pixabay.com/photo/2013/07/12/17/41/button-152243_960_720.png"
        inputHeight="150"
        inputWidth="300"
    ></app-basic-input>
    <app-basic-input
        inputId="Id009"
        inputName="Id009"
        inputWrapperClass="wrapper-custom-css"
        inputLabel="Choose your favourite ice-cream flavor"
        inputLabelClass="label-custom-css"
        inputClass="my-css-class"
        inputForm="{{ formId }}"
        inputListId="fav-ice-cream"
        inputListOptions='[{"label":"Chocolate","value":"xoco"},{"label":"Coconut","value":"coco"},{"label":"Mint","value":"mint"},{"label":"Strawberry","value":"strawberry"}]'
        inputPlaceholder="Select your favourite ice-cream"
    ></app-basic-input>
    <app-basic-input
        inputId="Id010"
        inputName="Id010"
        inputWrapperClass="wrapper-custom-css"
        inputLabel="Postal code"
        inputLabelClass="label-custom-css label-custom-css-var"
        inputClass="my-css-class"
        inputForm="{{ formId }}"
        inputPattern="[a-z A-Z]{2}[0-9]{4}"
        inputPlaceholder="Type postal code: 2 letters + 4 digits"
    ></app-basic-input>
    <app-basic-input
        inputId="Id011"
        inputName="Id011"
        inputType="range"
        inputWrapperClass="wrapper-custom-css"
        inputLabel="Select a range (in steps ... 0, 25, 50, 75, 100)"
        inputLabelClass="label-custom-css label-custom-css-var"
        inputClass="my-css-class"
        inputForm="{{ formId }}"
        inputMin="0"
        inputMax="100"
        inputStep="10"
        inputValue="40"
    ></app-basic-input>
    <div class="wrapper-custom-css">
        <app-basic-input
            inputId="Id012-a"
            inputName="Id012"
            inputType="radio"
            inputWrapperClass="wrapper-custom-css-alt"
            inputLabel="Click for baguette"
            inputLabelClass="label-custom-css"
            inputClass="my-css-class"
            inputForm="{{ formId }}"
            inputValue="baguette"
        ></app-basic-input>
        <app-basic-input
            inputId="Id012-b"
            inputName="Id012"
            inputType="radio"
            inputWrapperClass="wrapper-custom-css-alt"
            inputLabel="Click for croissant"
            inputLabelClass="label-custom-css"
            inputClass="my-css-class"
            inputForm="{{ formId }}"
            inputValue="croissant"
        ></app-basic-input>
        <app-basic-input
            inputId="Id012-c"
            inputName="Id012"
            inputType="radio"
            inputWrapperClass="wrapper-custom-css-alt"
            inputLabel="Click for focaccia"
            inputLabelClass="label-custom-css"
            inputClass="my-css-class"
            inputForm="{{ formId }}"
            inputValue="focaccia"
        ></app-basic-input>
    </div>
    <app-basic-input
        inputId="Id013"
        inputName="Id013"
        inputType="button"
        inputWrapperClass="wrapper-custom-css-alt"
        inputLabel="Click to show/hide a popup"
        inputValue="Click for popup"
        inputLabelClass="label-custom-css"
        inputClass="my-css-class"
        inputForm="{{ formId }}"
        inputPopovertarget="popup-id"
    ></app-basic-input>
    <app-basic-input
        inputId="Id014"
        inputName="Id014"
        inputType="reset"
        inputWrapperClass="wrapper-custom-css-alt"
        inputLabel="Button <input type='reset'/>"
        inputValue="reset-button-clicked"
        inputLabelClass="label-custom-css"
        inputClass="my-css-class"
        inputForm="{{ formId }}"
        inputPopovertarget="popup-id"
    ></app-basic-input>
    <app-basic-input
        inputId="Id015"
        inputName="Id015"
        inputType="submit"
        inputWrapperClass="wrapper-custom-css-alt"
        inputLabel="Button <input type='submit'/>"
        inputValue="submit-button-clicked"
        inputLabelClass="label-custom-css"
        inputClass="my-css-class"
        inputForm="{{ formId }}"
        inputPopovertarget="popup-id"
    ></app-basic-input>

    <div popover id="popup-id">
        <h2>William Shakespeare, All's Well That Ends Well</h2>
        <h3>Quote</h3>
        <p>
            "Love all, trust a few, Do wrong to none: be able for thine enemy Rather in power
            than use; and keep thy friend Under thy own life's key: be check'd for silence, But
            never tax'd for speech.""
        </p>
    </div>
</form>

<form id="{{ formId2 }}">
    <app-basic-text-area
        textAreaId="Id016"
        textAreaName="Id016"
        textAreaForm="{{ formId2 }}"
        textAreaWrapperClass="wrapper-custom-css-alt"
        textAreaLabel="Write a sentence"
        textAreaLabelClass="label-custom-css label-custom-css-var"
        textAreaClass="my-css-class"
    ></app-basic-text-area>
    <app-basic-text-area
        textAreaId="Id017"
        textAreaName="Id017"
        textAreaForm="{{ formId2 }}"
        textAreaWrapperClass="wrapper-custom-css-alt"
        textAreaLabel="Write another sentence"
        textAreaLabelClass="label-custom-css label-custom-css-var"
        textAreaClass="my-css-class"
        textAreaRows="3"
        textAreaValue="Hello there...."
        textAreaRequired="true"
        textAreaDisabled="true"
    ></app-basic-text-area>
    <app-basic-fieldset
        fieldsetClass="fieldset-custom"
        fieldsetLegendClass="fieldset-legend-custom"
        fieldsetName="radio-set-name"
        fieldsetForm="{{ formId2 }}"
        fieldsetDisabled="false"
        fieldsetLegend="Choose your <strong>favorite</strong> breakfast for today *"
        fieldsetInputs='[{"label":"Fruit","value":"fruit","id":"fruit-id"},{"label":"Cereals &amp; milk","value":"cereals-milk","checked":true},{"label":"French toast &amp; jam","value":"toast-jam"},{"label":"Sausage &amp; beans","value":"sausage-beans","disabled":true},{"label":"Scrambled eggs &amp; bacon","value":"eggs-bacon","required":true}]'
        fieldsetType="radio"
    ></app-basic-fieldset>
    <app-basic-select
        selectId="Id018"
        selectName="Id018"
        selectForm="{{ formId2 }}"
        selectWrapperClass="wrapper-custom-css-alt"
        selectLabel="Select an option: "
        selectLabelClass="label-custom-css label-custom-css-var"
        selectClass="my-css-class"
        selectOptions='[{"label":"Please select an option","value":" ","disabled":true,"selected":true},{"label":"Andrew Ash","value":"aaa"},{"label":"Brice Brown","value":"bbb"},{"label":"Cecile Crown","value":"ccc"},{"label":"Diana Doe","value":"ddd"},{"label":"Edgar Eddington","value":"eee"}]'
    ></app-basic-select>
    <app-basic-select
        selectId="Id019"
        selectName="Id019"
        selectForm="{{ formId2 }}"
        selectWrapperClass="wrapper-custom-css-alt"
        selectLabel="Select another option: "
        selectLabelClass="label-custom-css label-custom-css-var"
        selectClass="my-css-class"
        selectOptions='[{"label":"Please select an option","value":" ","disabled":true,"selected":true}]'
        selectOptionsGroup='[{"label":"Group 1","disabled":false,"options":[{"label":"Andrew Ash","value":"aaa"},{"label":"Brice Brown","value":"bbb"}]},{"label":"Group 2","disabled":false,"options":[{"label":"Cecile Crown","value":"ccc"},{"label":"Diana Doe","value":"ddd"},{"label":"Edgar Eddington","value":"eee"}]}]'
    ></app-basic-select>
    <app-basic-button
        buttonId="Id020"
        buttonName="Id020"
        buttonClass="custom-class"
        buttonForm="{{ formId2 }}"
        buttonType="reset"
        buttonValue="click-reset-button"
        buttonInnerHTML="This is a <strong>RESET</strong> button"
    ></app-basic-button>
    <app-basic-button
        buttonId="Id021"
        buttonName="Id021"
        buttonClass="custom-class"
        buttonForm="{{ formId2 }}"
        buttonType="submit"
        buttonValue="click-submit-button"
        buttonInnerHTML="This is a <strong>SUBMIT</strong> button"
    ></app-basic-button>
</form>
```

## FormExample.component.ts code

```ts
import { Component, ViewEncapsulation } from '@angular/core';
import { BasicInputComponent } from '../BasicInput/BasicInput.component';
import { BasicFieldsetComponent } from '../BasicFieldset/BasicFieldset.component';
import { BasicButtonComponent } from '../BasicButton/BasicButton.component';
import { BasicTextAreaComponent } from '../BasicTextArea/BasicTextArea.component';
import { BasicSelectComponent } from '../BasicSelect/BasicSelect.component';

@Component({
  selector: 'app-form-example',
  standalone: true,
  imports: [
    BasicInputComponent,
    BasicFieldsetComponent,
    BasicButtonComponent,
    BasicTextAreaComponent,
    BasicSelectComponent
  ],
  templateUrl: './form.component.html',
  styleUrl: './form.component.scss',
  encapsulation: ViewEncapsulation.None
})
export class FormComponent {
  formId: string = 'myFormId';
  formId2: string = 'myFormId2';
}
```

## FormExample.vue without styles

![image_Angular_no_styles](https://github.com/SolidLabResearch/solid-sfef-cli/assets/127122965/f5b9aa99-08a6-4617-9c7e-7f8cc8513a63)

(screenshot from Chrome)

## FormExample.vue with minimal styles

The outline color **green** and **red** around the form elements are using default pseudo-classes `:valid` and `:invalid` as an indication of the default form validation.

![image_Angular_styles](https://github.com/SolidLabResearch/solid-sfef-cli/assets/127122965/ee852057-e0df-4a63-a376-ea84e88b46bc)

(screenshot from Chrome)