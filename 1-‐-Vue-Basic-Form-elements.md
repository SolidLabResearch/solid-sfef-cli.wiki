The file **FormExample.vue** is intended to show/test the options available in pre-defined Vue Basic components:

- BasicButton.vue
- BasicFieldset.vue
- BasicInput.vue
- BasicOption.vue
- BasicSelect.vue
- BasicTextarea.vue

As previously commented all possible attributes an interdependencies are taking in account.

e.g. for **BasicInput.vue**:

for the `<input>` element, we are considering following attributes :

_`type`, `id`, `name`, `accept`, `alt`, `autocomplete`, `capture`, `checked`, `dirname`, `disabled`, `form`, `formaction`, `formenctype`, `formmethod`, `formvalidate`, `formtarget`, `height`, `list`, `max`, `maxlength`, `min`, `minlength`, `multiple`, `pattern`, `placeholder`, `popovertarget`, `popovertargetaction`, `readonly`, `required`, `size`, `src`, `step`, `value`_ and  _`width`_, along with some CSS classes.

On the wrapper element (around the `<label>` and `<input>`) it's possible to add one or more CSS classes (_inputWrapperClass_).

Related to the `<label>`, there's again an option to add one or more CSS classes to it (_inputLabelClass_)
The possibility to add additional information (floating, second line, hover,..) is also available, along with one or more CSS classes (_inputAdditionalInfo_ and _inputLabelInfoClass_).

```vue
        <BasicInput
            inputType="text"
            inputId="place-name"
            inputName="place-name"
            :inputForm="formId"
            inputWrapperClass="input-wrapper"
            inputClass="input-input"
            inputLabel="Place name *"
            inputAdditionalInfo="Name of the place or area."
            inputLabelClass="input-label"
            inputLabelInfoClass="input-label--floating, xtra-info"
            :inputRequired="true"
        />
```

which translates to

```html
<div class="basic-input input-wrapper">
   <div class="input-label">
      <label for="place-name">
          Place name *
      </label>
      <span id="place-name-info" class="input-label--floating xtra-info">
          Name of the place or area.
      </span>
   </div>
   <input class="input-input" type="text" id="place-name" name="place-name"
          form="form-address" required="" aria-describedby="place-name-info">
</div>
```

# FormExample.vue code

```vue
<template>
    <form :id="formId">
        <BasicInput
            inputId="given-name"
            inputName="given-name"
            :inputForm="formId"
            :inputMinlength="3"
            :inputMaxlength="8"
            inputPlaceholder="Type name between 3 and 8 characters"
            :inputRequired="true"
            inputLabel="Name *"
        />
        <BasicInput
            inputId="family-name"
            inputName="family-name"
            :inputForm="formId"
            inputAutocomplete="family-name"
            inputPlaceholder="Type family name"
            :inputRequired="true"
            inputLabel="Surname *"
        />
        <BasicInput
            inputId="street-address"
            inputName="street-address"
            :inputForm="formId"
            inputAutocomplete="street-address"
            inputPlaceholder="Type street Address"
            inputLabel="Street address"
        />
        <BasicInput
            inputType="number"
            inputId="house-number"
            inputName="house-number"
            :inputForm="formId"
            :inputMax="25"
            :inputMin="1"
            inputPlaceholder="Type the house number between 1 and 25, only numbers"
            inputLabel="House number"
        />
        <BasicInput
            inputId="postal-code"
            inputName="postal-code"
            :inputForm="formId"
            inputPlaceholder="Type postal code"
            inputLabel="Postal code"
            inputLabelClass="input-label"
            inputAdditionalInfo="For a valid postal code, it must be: 2 letters + 4 digits"
            inputLabelInfoClass="xtra-info"
            inputPattern="[a-z A-Z]{2}[0-9]{4}"
        />
        <BasicInput
            inputId="city"
            inputName="city"
            :inputForm="formId"
            inputPlaceholder="Type the City name"
            inputLabel="City"
        />
        <BasicInput
            inputType="email"
            inputId="my-email"
            inputName="my-email"
            :inputForm="formId"
            inputPlaceholder="Type a valid email address"
            :inputRequired="true"
            inputLabel="E-mail"
        />
        <BasicInput
            inputType="tel"
            inputId="mobile"
            inputName="mobile"
            :inputForm="formId"
            inputPlaceholder="Type phone number"
            :inputRequired="true"
            inputLabel="Mobile number"
        />
        <BasicInput
            inputType="password"
            inputId="my-password"
            inputName="my-password"
            :inputForm="formId"
            inputPlaceholder="Type a password"
            inputLabel="Enter a password"
        />
        <hr />
        <BasicInput
            inputId="ice-cream"
            inputName="ice-cream"
            :inputForm="formId"
            inputPlaceholder="Select your favourite ice-cream"
            inputLabel="Choose your favourite ice-cream flavor"
            inputListId="fav-ice-cream"
            :inputListOptions="[
                { label: 'Chocolate', value: 'xoco' },
                { label: 'Coconut', value: 'coco' },
                { lable: 'Mint', value: 'mint' },
                { label: 'Strawberry', value: 'strawberry' },
                { label: 'Vanilla', value: 'vanilla' },
            ]"
        />
        <BasicInput
            inputType="password"
            inputId="my-second-password"
            inputName="my-second-password"
            :inputForm="formId"
            inputPlaceholder="Type a password"
            inputLabel="Enter a password"
        />
        <BasicInput
            inputType="range"
            inputId="some-range"
            inputName="some-range"
            :inputForm="formId"
            :inputMin="0"
            :inputMax="100"
            :inputStep="25"
            inputLabel="Select a range (in steps ... 0, 25, 50, 75, 100)"
        />
        <BasicInput
            inputType="search"
            inputId="my-search"
            inputName="my-search"
            :inputForm="formId"
            inputPlaceholder="Type to search"
            inputLabel="Search"
        />
        <BasicInput
            inputType="file"
            inputId="file-names"
            inputName="file-names"
            :inputForm="formId"
            inputAccept=".jpg,.pdf,video/*"
            :inputMultiple="true"
            inputLabel="Select some files (.jpg, .pdf or any video)"
        />
        <BasicInput
            inputType="time"
            inputId="time-id"
            inputName="time-name"
            :inputForm="formId"
            inputLabel="Time (only steps of 5 minutes are valid)"
            :inputStep="300"
        />
        <BasicInput
            inputType="date"
            inputId="date-id"
            inputName="date-name"
            :inputForm="formId"
            inputLabel="Date (valid every 7 days)"
            :inputStep="7"
        />
        <BasicInput
            inputType="date"
            inputId="date-id"
            inputName="date-name"
            :inputForm="formId"
            inputLabel="Date (any date is valid)"
            inputStep="any"
        />
        <BasicInput
            inputType="url"
            inputId="url-id"
            inputName="url-name"
            :inputForm="formId"
            inputLabel="Enter a secure url"
            inputPlaceholder="https://example.com"
            inputPattern="https://.*"
        />
        <BasicInput
            inputClass="input-button-class"
            inputType="button"
            inputId="popover-id"
            inputName="popover-name"
            :inputForm="formId"
            inputLabel="Click to show/hide a popup"
            inputValue="Click for popup"
            inputPopovertarget="popup-id"
        />
        <hr />
        <BasicInput
            inputClass="input-image-class"
            inputType="image"
            inputId="imatge-id"
            inputName="imatge-name"
            :inputForm="formId"
            inputPlaceholder="bubu"
            inputAlt="alt text for image"
            inputLabel="Input with type='image'"
            inputSrc="https://cdn.pixabay.com/photo/2013/07/12/17/41/button-152243_960_720.png"
            :inputHeight="120"
        />
        <BasicInput
            inputClass="input-button-class"
            inputType="button"
            inputId="button-id"
            inputName="button-name"
            :inputForm="formId"
            inputLabel="Input with type='button'"
            inputValue="button-clicked"
        />
        <BasicInput
            inputClass="input-button-class"
            inputType="submit"
            inputId="submit-button-id"
            inputName="submit-button-name"
            :inputForm="formId"
            inputLabel="Input with type='submit'"
            inputValue="submit-button-clicked"
        />
        <BasicInput
            inputClass="input-button-class"
            inputType="reset"
            inputId="reset-button-id"
            inputName="reset-button-name"
            :inputForm="formId"
            inputLabel="Input with type='reset'"
            inputValue="reset-button-clicked"
        />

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

    <form :id="formIdTwo">
        <div>
            <BasicInput
                inputType="checkbox"
                inputId="checkbox-solo-id"
                inputName="checkbox-solo-name"
                :inputForm="formIdTwo"
                inputLabel="Input type='checkbox' for baguette"
                :inputChecked="true"
                inputValue="baguette"
            />
            <BasicInput
                inputType="radio"
                inputId="radio-solo-id"
                inputName="radio-solo-name"
                :inputForm="formIdTwo"
                inputLabel="Input type='radio' for croissant"
                inputValue="croissant"
            />
        </div>
        <div>
            <BasicFieldset
                fieldsetClass="fieldset-custom"
                fieldsetLegendClass="fieldset-legend-custom"
                fieldsetName="radio-set-name"
                :fieldsetForm="formIdTwo"
                :fieldsetDisabled="false"
                fieldsetLegend="Choose your favorite <strong style='color:darkorange'>breakfast</strong> for today *"
                fieldsetType="radio"
                :fieldsetInputs="[
                    { label: 'Fruit', value: 'fruit', id: 'fruit-id' },
                    { label: 'Cereals &amp; milk', value: 'cereals-milk', checked: true },
                    { label: 'French toast &amp; jam', value: 'toast-jam' },
                    { label: 'Sausage &amp; beans', value: 'sausage-beans', disabled: true },
                    { label: 'Scrambled eggs &amp; bacon', value: 'eggs-bacon', required: true },
                ]"
            />
        </div>
        <div>
            <BasicFieldset
                fieldsetClass="fieldset-custom"
                fieldsetName="checkbox-set-name"
                :fieldsetForm="formIdTwo"
                :fieldsetDisabled="false"
                fieldsetLegend="Choose one or more of your favorite desserts *"
                fieldsetType="checkbox"
                :fieldsetInputs="[
                    { label: 'Apple pie', value: 'apple-pie', id: 'apple-pie-id' },
                    { label: 'Baklava', value: 'baklava', checked: true },
                    { label: 'Chocolate brownie', value: 'chocolate-brownie' },
                    { label: 'Season fruit', value: 'fruit', disabled: true },
                    { label: 'Ice-cream *', value: 'ice-cream', required: true },
                ]"
            />
        </div>

        <div>
            <BasicButton
                buttonClass="custom-class"
                :buttonForm="formIdTwo"
                buttonName="button-one"
                buttonInnerHTML="This is a <strong style='color:darkgreen'>SUBMIT</strong> button"
                buttonValue="submit-breakfast"
            />
            <BasicButton
                buttonClass="custom-class"
                :buttonForm="formIdTwo"
                buttonName="button-two"
                buttonInnerHTML="This is a <strong style='color:darkred'>RESET</strong> button"
                buttonType="reset"
                buttonValue="reset-breakfast"
            />
        </div>

        <div>
            <BasicButton
                buttonClass="custom-class"
                :buttonForm="formIdTwo"
                buttonName="button-three"
                buttonInnerHTML="This is a <strong style='color:darkorange'>POPUP</strong> button"
                buttonPopovertarget="popup-id-two"
                buttonType="button"
                buttonValue="popup-breakfast"
            />
        </div>
        <div popover id="popup-id-two">
            <h2>Breakfast</h2>
            <h3>Quotes</h3>
            <p>
                "Eat breakfast like a king, lunch like a prince, and dinner like a pauper." - ...<br />
                "Breakfast is everything. ...<br />
                "Breakfast is the most important meal of the day." - ...<br />
                "The only thing better than brunch is breakfast for dinner." - ... <br />
                "To eat well in the morning, I always have breakfast for dinner."
            </p>
        </div>
    </form>

    <form :id="formIdThree">
        <BasicTextArea
            :textAreaAutofocus="true"
            :textAreaForm="formIdThree"
            textAreaName="shakespeare-one"
            :textAreaCols="40"
            :textAreaRows="7"
            textAreaLabel="Hamlet, by W. Shakespeare"
            textAreaValue="To be, or not to be: that is the question:
Whether 'tis nobler in the mind to suffer
The slings and arrows of outrageous fortune,
Or to take arms against a sea of troubles,
And by opposing end them? To die: to sleep;
No more; and by a sleep to say we end
The heart-ache and the thousand natural shocks
That flesh is heir to, 'tis a consummation
Devoutly to be wish'd. To die, to sleep;
To sleep: perchance to dream: ay, there's the rub;"
        />
        <div>
            <BasicTextArea
                :textAreaForm="formIdThree"
                textAreaName="shakespeare-two"
                :textAreaCols="20"
                :textAreaRows="4"
                textAreaLabel="As you like it, by W. Shakespeare"
                textAreaValue="The fool doth think he is wise, but the wise man knows himself to be a fool..."
            />
        </div>
        <div>
            <BasicSelect
                :selectForm="formIdThree"
                selectName="select-one"
                selectLabel="Select an option: "
                :selectOptions="[
                    { label: 'Please select an option', value: '', disabled: true, selected: true },
                    { label: 'Andrew Ash', value: 'aaa' },
                    { label: 'Brice Brown', value: 'bbb' },
                    { label: 'Cecile Crown', value: 'ccc' },
                    { label: 'Diana Doe', value: 'ddd' },
                    { label: 'Edgar Eddington', value: 'eee' },
                ]"
            />
        </div>
        <BasicSelect
            :selectForm="formIdThree"
            selectName="select-two"
            selectLabel="Select another option from the groups: "
            :selectOptions="[
                { label: 'Please select an option', value: '', disabled: true, selected: true },
            ]"
            :selectOptionsGroup="[
                {
                    label: 'Group 1',
                    disabled: false,
                    options: [
                        { label: 'Andrew Ash', value: 'aaa' },
                        { label: 'Brice Brown', value: 'bbb' },
                    ],
                },
                {
                    label: 'Group 2',
                    disabled: false,
                    options: [
                        { label: 'Cecile Crown', value: 'ccc' },
                        { label: 'Diana Doe', value: 'ddd' },
                        { label: 'Edgar Eddington', value: 'eee' },
                    ],
                },
            ]"
        />
    </form>
</template>

<script lang="ts">
import { defineComponent } from "vue";
import BasicInput from "./form-elements/BasicInput.vue";
import BasicFieldset from "./form-elements/BasicFieldset.vue";
import BasicButton from "./form-elements/BasicButton.vue";
import BasicTextArea from "./form-elements/BasicTextArea.vue";
import BasicSelect from "./form-elements/BasicSelect.vue";

export default defineComponent({
    name: "FormTest",
    components: {
        BasicInput,
        BasicFieldset,
        BasicButton,
        BasicTextArea,
        BasicSelect,
    },
    props: {
        formId: {
            type: String,
            default: "form-test",
        },
        formIdTwo: {
            type: String,
            default: "form-test-two",
        },
        formIdThree: {
            type: String,
            default: "form-test-three",
        },
    },
});
</script>
```

# FormExample.vue without styles

![Form without styles][1](https://github.com/SolidLabResearch/solid-sfef-cli/assets/127122965/775829c1-5f6e-4575-86a7-02f6d1b9d87c)

[1]: screenshot from Chrome

# FormExample.vue with minimal styles

The outline color **green** and **red** around the form elements are using default pseudo-classes `:valid` and `:invalid` as an indication of the default form validation.



![Form with minimal styles][2](https://github.com/SolidLabResearch/solid-sfef-cli/assets/127122965/520c5fe3-b27e-4b94-9bfc-4af90fdc63ea)

[2]: screenshot from Chrome