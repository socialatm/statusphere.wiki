```js
import axios from 'axios';

const handleSubmit = async (event) => {
  event.preventDefault();

  const form = event.target;
  const formData = new FormData(form);

  try {
    const response = await axios.post('/your-api-endpoint', formData);
    console.log('Form submitted successfully:', response.data);
  } catch (error) {
    console.error('Error submitting form:', error);
  }
};

const form = document.getElementById('my-form');
form.addEventListener('submit', handleSubmit);
```