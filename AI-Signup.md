This tech spec outlines the implementation details of a multiple steps registration in form of prompt questions / answers.

# User Interface:
   - Implement the form UI using HTML, CSS / Bootstrap, and vanilla JavaScript ES6.
   - UI should be responsive.
   - Create HTML template for each step and load it when necessary.
   - The flow should be chat style, so after each step is loaded, just append the content so user could scroll through previous steps and check his prompts. no need to remove the previous template content.
   - Use a container element in the HTML to hold the form.
   - Dynamically render the UI for each step based on the current index.
   - since steps could be displayed multiple times, it should contains dynamically generated IDs (company-info-1, company-info-2, ...) to distinguish it from elements of previous ones.
   - Previous steps are not editable. **(_what to do if the user needs to change some info /reset the process_)?**

   ```javascript
   const renderCompanyInfo = () => {
     const stepContainer = document.getElementById('company-info-1');
     // rest of logic and for manipulation goes here
     // all previous steps data are stored in state if needed
   };
   ```
# State Management:
   - Create a state object to store the form state.
   - to make easier to add more intermediate steps in the future or to change the steps order, lets focus on event driven concept and not rely on steps. this means each template will assign the events for the buttons including the one that handles loading the next step. 
   - Initialize the state object with default values.

   ```javascript
   const formState = {
     answers: {},
     // ... other relevant data
   };
   ```

# Form Submission and Data Storage:
   - Implement a function to submit the form data to the server at last step.
   - Collect the answers from all steps and send them as a single payload.

   ```javascript
   const submitForm = () => {
     const formData = {
       companyInfo: formState.answers.companyInfo,
       initialFeatures: formState.answers.initialFeatures,
       // ... gather answers for other steps
     };

     // Send form data to the server for processing
   };
   ```

# Event Listeners:
   - Attach event listeners to all UI elements when needed.
   - Trigger navigation functions or form submission based on user actions.

   ```javascript
   addFeaturesBtn.addEventListener('click', initLogoScreen);
   selectLogo.addEventListener('click', initBrandingScreen);
   // ... add event listeners for other UI elements
   ```
