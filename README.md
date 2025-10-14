Here's your cleaned-up and properly formatted README.md with correct Markdown syntax, consistent headers, spacing, code blocks, and improved readability — suitable for publishing to the Camunda Marketplace:
________________________________________
# 🤖 Perplexity AI Connector for Camunda

Call [Perplexity AI](https://www.perplexity.ai/) directly from your **Camunda 8** processes using this connector.  
Built using the official [Camunda HTTP JSON Connector](https://docs.camunda.io/docs/components/connectors/out-of-the-box-connectors/http-json-connector/), it enables seamless integration of AI-powered answers and language generation in your BPMN workflows — no custom code required.

---

## 📦 Connector Details

| Property             | Value                                                             |
|----------------------|-------------------------------------------------------------------|
| **Name**             | Perplexity Connector                                              |
| **ID**               | `d4437635-95f9-4634-a1ad-bae868128de4`                            |
| **Version**          | `1.0.0`                                                           |
| **Connector Type**   | `io.camunda:http-json:1`                                          |
| **Supported Elements** | `Service Task`, `Start Event`, `Intermediate Catch Event`     |
| **Category**         | Connectors                                                        |

---

## 🎯 Use Cases

Use this connector to:

- Ask questions or prompts to Perplexity AI
- Use AI-generated responses to enrich workflows
- Integrate LLMs into decision-based flows without writing code

---

## ⚙️ How It Works

This connector sends a `POST` request to the Perplexity AI endpoint:

https://api.perplexity.ai/chat/completions

It submits a prompt and model, then retrieves the AI's response from the `choices[0].message.content` field in the API response.

---

## 📥 Inputs

| Name     | Type     | Required | Description                                      |
|----------|----------|----------|--------------------------------------------------|
| `apiKey` | `String` | ✅ Yes   | Your Perplexity API key (Bearer token)          |
| `prompt` | `String` | ✅ Yes   | The message/question to send to the AI          |
| `model`  | `String` | ❌ No    | The model to use (e.g., `pplx-70b-chat`)         |

### 🔐 Internal Headers (auto-configured)

- `Content-Type`: `application/json`
- `Authorization`: `Bearer {{apiKey}}`

---

## 📤 Output

| Variable  | Type     | Description                             |
|-----------|----------|-----------------------------------------|
| `result`  | `String` | The AI-generated answer from Perplexity |

### Expression used:

```feel
= response.body.choices[0].message.content`
```
You can modify this expression to extract other fields like citations, search_results, etc.
________________________________________
## How to Use
1.	Import the element template (.json) into your Camunda Modeler.
2.	Drag a Service Task, Message Start Event, or Intermediate Catch Event into your BPMN diagram.
3.	Apply the “Perplexity Connector” template to the element.
4.	Configure the following fields:
o	API Key
o	Prompt
o	(Optional) Model
________________________________________
🧠 Example Prompt
What is the difference between a black hole and a neutron star?
________________________________________
🧪 Example Request Body
```json 
  { "choices": [ 
      { "message": {
            "role": "assistant", 
            "content": "Quantum computing is a new type of computing..." 
          }
      } 
    ] 
  }
```
________________________________________
🧾 Example Output
```json 
{
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": "Quantum computing is a new type of computing..."
      }
    }
  ]
}
```
________________________________________
✅ Supported Models
The model input can accept any model supported by the Perplexity API, including:
•	sonar
•	pplx-7b-chat
•	pplx-70b-chat
Refer to the Perplexity API docs for an up-to-date list of models.
________________________________________
🧱 Compatibility
•	✅ Camunda 8 SaaS and Self-Managed
•	✅ Works with Camunda’s Connectors Runtime
•	✅ Based on official http-json connector
________________________________________
📄 License
This connector builds on the Camunda HTTP JSON Connector, which is licensed under the Apache 2.0 License.
________________________________________
🙋‍♂️ Support
For questions, issues, or suggestions:
•	Open an issue in the GitHub repository where this connector is hosted
•	Or ask on the Camunda Forum
________________________________________
🔗 Resources
•	Perplexity API Documentation
•	Camunda HTTP JSON Connector
•	Camunda Marketplace
________________________________________
📎 Next Steps
•	Save this as README.md in your connector’s project/repository.
•	Include this file when submitting to the Camunda Marketplace.

