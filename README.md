# oddball-code-challenge-repo-1758292934074-sampson-frontend

# Coding Challenge

## Problem Description
Hello Bryce! As part of the application process for the frontend position, you will be tasked with creating a simple form using React. This challenge is designed to assess your skills at a junior level, focusing on your ability to build reusable components, manage form state, and ensure basic form validation.

## Requirements
1. Create a form with the following fields: Name, Email, and Message.
2. Ensure that the Name and Email fields are required.
3. Implement basic validation for the Email field to ensure it contains a valid email format.
4. Display error messages below each field if validation fails.
5. On successful submission, display a success message.
6. Ensure that the form is responsive and follows basic accessibility standards.

## Technical Specifications  
- You must use React for this challenge.
- Use functional components and hooks (e.g., useState).
- The form should not submit if there are validation errors.
- Use CSS to style the form minimally.

## Starter Files

### File 1: App.js
```javascript
import React, { useState } from 'react';
import './App.css';

function App() {
    const [name, setName] = useState('');
    const [email, setEmail] = useState('');
    const [message, setMessage] = useState('');
    const [errors, setErrors] = useState({});

    const validateEmail = (email) => {
        const re = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;
        return re.test(email);
    };

    const handleSubmit = (e) => {
        e.preventDefault();
        let formErrors = {};

        if (!name) {
            formErrors.name = 'Name is required';
        }
        if (!email) {
            formErrors.email = 'Email is required';
        } else if (!validateEmail(email)) {
            formErrors.email = 'Email is not valid';
        }

        if (Object.keys(formErrors).length === 0) {
            alert('Form submitted successfully!');
        } else {
            setErrors(formErrors);
        }
    };

    return (
        <div className="App">
            <h1>Contact Us</h1>
            <form onSubmit={handleSubmit}>
                <div>
                    <label>Name:</label>
                    <input
                        type="text"
                        value={name}
                        onChange={(e) => setName(e.target.value)}
                    />
                    {errors.name && <p className="error">{errors.name}</p>}
                </div>
                <div>
                    <label>Email:</label>
                    <input
                        type="text"
                        value={email}
                        onChange={(e) => setEmail(e.target.value)}
                    />
                    {errors.email && <p className="error">{errors.email}</p>}
                </div>
                <div>
                    <label>Message:</label>
                    <textarea
                        value={message}
                        onChange={(e) => setMessage(e.target.value)}
                    />
                </div>
                <button type="submit">Submit</button>
            </form>
        </div>
    );
}

export default App;
```

### File 2: App.css  
```css
.App {
    max-width: 600px;
    margin: auto;
    padding: 20px;
    border: 1px solid #ccc;
    border-radius: 5px;
}

.error {
    color: red;
    font-size: 0.8em;
}
```

## Sample Data (if applicable)
N/A

## Evaluation Criteria
- Correctness: Does the form validate inputs correctly?
- Usability: Is the form user-friendly and responsive?
- Code Quality: Is the code clean, well-structured, and easy to read?

## Submission Instructions
Please submit your completed files as a ZIP archive containing `App.js` and `App.css`. Ensure your code is functional and ready to run.