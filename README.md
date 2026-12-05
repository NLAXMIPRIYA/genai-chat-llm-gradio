# Development and Deployment of a Chat with LLM Application Using Gradio

## AIM

To design and develop an interactive chatbot application using a Large Language Model (LLM), Falcon-40B-Instruct, and the Gradio framework. The application allows users to enter prompts and receive AI-generated responses through a simple web interface.

## PROBLEM STATEMENT

Interacting with Large Language Models often requires programming knowledge or access to complex interfaces. The objective of this experiment is to develop a user-friendly chatbot application that allows users to communicate with an LLM through a web interface.

The application uses the Falcon language model hosted through a Hugging Face inference endpoint and Gradio to provide an interactive user experience.

## TECHNOLOGIES USED

- Python
- Falcon-40B-Instruct
- Hugging Face Inference API
- Requests
- Gradio
- Python dotenv
- DeepLearning.AI Jupyter Environment

## DESIGN STEPS

1. Import the required Python libraries.
2. Load the Hugging Face API key and Falcon endpoint from environment variables.
3. Configure the request timeout.
4. Check the availability of the Falcon inference endpoint.
5. Initialize the Falcon client.
6. Test the endpoint using a sample prompt.
7. Implement a Python function to send prompts and retrieve generated responses using the Requests library.
8. Create a Gradio generation function.
9. Design a Gradio interface containing a prompt textbox, token slider, and response textbox.
10. Launch the application using Gradio.

## PROGRAM

### 1. Import Libraries and Load Environment Variables

```python
import os
import json
import requests
import gradio as gr

from dotenv import load_dotenv, find_dotenv
from text_generation import Client

_ = load_dotenv(find_dotenv())

requests.adapters.DEFAULT_TIMEOUT = 60

hf_api_key = os.environ.get("HF_API_KEY")

print("Libraries imported successfully!")
print("Hugging Face API key available:", hf_api_key is not None)
```

### 2. Configure the Falcon Endpoint

```python
HF_API_FALCOM_BASE = os.environ.get("HF_API_FALCOM_BASE")

print("Falcon endpoint available:", HF_API_FALCOM_BASE is not None)
print("Endpoint:", HF_API_FALCOM_BASE if HF_API_FALCOM_BASE else "Not found")
```

### 3. Initialize the Falcon Client

```python
client = Client(
    HF_API_FALCOM_BASE,
    headers={
        "Authorization": f"Basic {hf_api_key}"
    },
    timeout=120
)

print("Falcon client initialized successfully!")
```

### 4. Test the Endpoint

```python
test_response = requests.post(
    HF_API_FALCOM_BASE,
    headers={
        "Authorization": f"Basic {hf_api_key}",
        "Content-Type": "application/json"
    },
    json={
        "inputs": "Has math been invented or discovered?",
        "parameters": {
            "max_new_tokens": 256
        }
    },
    timeout=120
)

print("Status Code:", test_response.status_code)
print("Content-Type:", test_response.headers.get("Content-Type"))
print("\nResponse preview:")
print(test_response.text[:1500])
```

### 5. Implement the Text Generation Function

The endpoint returned a JSON list containing the generated text. Therefore, the Requests library was used directly to retrieve the response.

```python
def generate_text(prompt, max_new_tokens=256):

    response = requests.post(
        HF_API_FALCOM_BASE,
        headers={
            "Authorization": f"Basic {hf_api_key}",
            "Content-Type": "application/json"
        },
        json={
            "inputs": prompt,
            "parameters": {
                "max_new_tokens": max_new_tokens
            }
        },
        timeout=120
    )

    response.raise_for_status()

    result = response.json()

    return result[0]["generated_text"]


prompt = "Has math been invented or discovered?"

answer = generate_text(prompt)

print(answer)
```

### 6. Create the Gradio Generation Function

```python
def generate(input, slider):
    output = generate_text(
        input,
        max_new_tokens=slider
    )
    return output
```

### 7. Create the Gradio Interface

```python
demo = gr.Interface(
    fn=generate,
    inputs=[
        gr.Textbox(label="Enter your prompt"),
        gr.Slider(
            minimum=1,
            maximum=1024,
            value=256,
            step=1,
            label="Max New Tokens"
        )
    ],
    outputs=gr.Textbox(label="Falcon Response"),
    title="Chat with Falcon LLM",
    description="Enter a question and get an AI-generated response."
)

print("Gradio interface created successfully!")
```

### 8. Launch the Application

```python
gr.close_all()

demo.launch(
    share=True,
    server_port=int(os.environ['PORT1'])
)
```

## ENVIRONMENT VARIABLES

Create a `.env` file and configure the following variables:

```env
HF_API_KEY=your_hugging_face_api_key
HF_API_FALCOM_BASE=your_falcon_inference_endpoint
PORT1=7860
```

**Note:** Do not upload your `.env` file or API key to GitHub. Add `.env` to `.gitignore`.

## OUTPUT

**1. Library Import**

All required libraries were imported successfully, and the Hugging Face API key was detected.

**2. Falcon Endpoint**

The Falcon endpoint was successfully detected.

**3. Client Initialization**

Falcon client initialized successfully.

**4. Endpoint Testing**

The endpoint returned HTTP status code `200` with a JSON response.

**5. Text Generation**

Sample Prompt:

`Has math been invented or discovered?`

Generated Response:

> Math has been both invented and discovered. It is a human invention in the sense that it is a system of rules and concepts that we have created to help us understand the world around us. However, it is also a discovery in the sense that it is a fundamental aspect of the universe that we have uncovered through our observations and experiments.


<img width="584" height="40" alt="image" src="https://github.com/user-attachments/assets/4d2be8b0-6d77-430d-9c9b-33ee4eaec717" />


**6. Gradio Interface**

The Gradio interface was created successfully with:
- Prompt input textbox
- Maximum new tokens slider
- Falcon response textbox

The application can be launched using the Gradio launch command.


<img width="1101" height="408" alt="image" src="https://github.com/user-attachments/assets/23eb56b6-e043-4ee8-ac3e-bfcf886ed8e6" />


## RESULT

Thus, a Chat with LLM application was developed using the Falcon language model and Gradio framework. The application successfully connected to the Hugging Face inference endpoint, generated responses for user prompts, and provided a graphical interface for interacting with the language model.
