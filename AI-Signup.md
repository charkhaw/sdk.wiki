This tech spec outlines the implementation details of a multiple steps registration form in for of prompt questions / answers.

# User Interface:
   - Implement the form UI using HTML, CSS / Bootstrap, and vanilla JavaScript ES6.
   - UI should be responsive.
   - Create HTML template for each step and load it when necessary.
   - The flow should be chat style, so after each step is loaded, just append the content so user could anytime scroll through previous steps and check his prompts.
   - Use a container element in the HTML to hold the form.
   - Dynamically render the UI for each step based on the current index. 
   - Previous steps are not editable. **(_what to do if the user needs to change some info_)?**

# State Management:
   - Create a state object to store the form state, including the current step and user answers.
   - Initialize the state object with default values.

   ```javascript
   const formState = {
     answers: {},
     // ... other relevant data
   };
   ```

3. Rendering Functions:
   - Implement rendering functions for each step to generate and display the corresponding UI.
   - Show or hide the steps based on the current step value.

   ```javascript
   const renderCurrentStep = () => {
     const container = document.getElementById('form-container');
     container.innerHTML = ''; // Clear previous step's content

     switch (formState.currentStep) {
       case 1:
         renderStepOneUI(container);
         break;
       case 2:
         renderStepTwoUI(container);
         break;
       // ... render functions for other steps
       default:
         renderFinalStepUI(container);
         break;
     }
   };

   const renderStepOneUI = (container) => {
     // Render Step 1 UI in the container
   };

   const renderStepTwoUI = (container) => {
     // Render Step 2 UI in the container
   };

   // ... render functions for other steps
   ```

4. Navigation Functions:
   - Implement functions to handle navigation between steps.
   - Update the current step value and trigger a re-render of the UI.

   ```javascript
   const goToPreviousStep = () => {
     if (formState.currentStep > 1) {
       formState.currentStep--;
       renderCurrentStep();
     }
   };

   const goToNextStep = () => {
     if (formState.currentStep < totalSteps) {
       formState.currentStep++;
       renderCurrentStep();
     }
   };
   ```

5. Form Submission and Data Storage:
   - Implement a function to submit the form data to the server.
   - Collect the answers from all steps and send them as a single payload.

   ```javascript
   const submitForm = () => {
     const formData = {
       step1: formState.answers.step1,
       step2: formState.answers.step2,
       // ... gather answers for other steps
     };

     // Send form data to the server for processing
   };
   ```

6. Event Listeners:
   - Attach event listeners to previous/next buttons and other UI elements.
   - Trigger navigation functions or form submission based on user actions.

   ```javascript
   previousButton.addEventListener('click', goToPreviousStep);
   nextButton.addEventListener('click', goToNextStep);
   submitButton.addEventListener('click', submitForm);
   // ... add event listeners for other UI elements
   ```

7. API Integration:
   - Integrate third-party APIs for steps that require external data or suggestions.
   - Implement functions to make API calls and handle responses.

   ```javascript
   const fetchSuggestions = () => {
     // Make API call to fetch suggestions based on user input
   };

   // ... other API integration functions
   ```

8. Error Handling and Validation:
   - Implement validation functions to validate user inputs for each step.
