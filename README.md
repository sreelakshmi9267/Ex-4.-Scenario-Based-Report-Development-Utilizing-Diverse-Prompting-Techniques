# Ex-4: Scenario-Based Report Development Utilizing Diverse Prompting Techniques

## Scenario

A retail store plans to introduce an AI-powered customer support chatbot to assist customers with product enquiries, order tracking, payment-related questions, returns, exchanges, and general support. The chatbot should communicate politely, provide relevant information, ask for clarification when required, and refer complex issues to human customer support representatives.

## Aim:

To design and develop an AI-powered chatbot that can answer customer inquiries, provide product and order support, and improve the overall customer experience in a retail environment using effective AI prompting techniques.

## Algorithm:

1. Define the chatbot's objectives and customer support tasks.

2. Collect common retail customer queries (product availability, order status, returns, payments, etc.).

3. Design prompts using different AI prompting techniques.

4. Test the chatbot with various customer questions.

5. Evaluate the chatbot's responses for accuracy, relevance, and user satisfaction.

6. Analyze the results and identify areas for improvement.

7. Document the experiment and prepare the final report.

## Prompts Using Different AI Prompting Techniques:

### 1. Zero-Shot Prompting

**Prompt:**
```text
You are an AI customer support chatbot for an online retail store. Answer the customer's question politely and accurately.

# Customer:
"Do you have wireless headphones under ₹3000?"
```

**Output:**
```text
Yes! You can explore wireless headphones under ₹3000. Popular brands to consider include boAt, Noise, and Realme. Please check the current product listings for availability and prices. Would you like recommendations based on battery life or sound quality?
```

### 2. One-Shot Prompting

**Prompt:**
```text
# Customer:
"How can I return a damaged product?"

# Assistant:
"You can request a return for a damaged product through the 'My Orders' section. Select the item, click 'Return', and choose 'Damaged Product' as the reason. Return eligibility depends on the store's policy."

# Customer:
"When will my order arrive?"
```

**Output:**
```text
You can check your estimated delivery date in the 'My Orders' section. Select your order to view the latest delivery status and expected arrival date.
```

### 3. Few-Shot Prompting

**Prompt:**
```text
Respond to customer questions using the following examples.

# Example 1:
Customer: "How can I track my order?"
Assistant: "Open the shopping application, go to 'My Orders', and select your order to check its tracking status."

# Example 2:
Customer: "Can I cancel my order?"
Assistant: "Go to 'My Orders', select the order, and check whether the cancellation option is available."

# Customer:
"How can I exchange a product?"
```

**Output:**
```text
You can exchange a product by visiting the 'My Orders' section. Select the product and check whether the exchange option is available. Choose the required replacement option and follow the instructions. Exchange eligibility depends on the store's policy.
```

### 4. Role-Based Prompting

**Prompt:**
```text
Act as a professional customer support assistant for an online retail store. Help customers with product enquiries, payment issues, order tracking, returns, and exchanges. Use polite and simple language. Ask for additional information when necessary. Never provide unverified information and refer complicated issues to human support.

# Customer:
"I was charged twice for the same order. What should I do?"
```

**Output:**
```text
I'm sorry for the inconvenience. Please check your bank statement to verify both transactions. Keep the transaction reference numbers available and contact our payment support team through the authorised support channel. They can verify the transactions and guide you regarding the refund process.
```

### 5. Contextual Prompting

**Prompt:**
```text
A customer purchased a washing machine from an online retail store. The customer wants to know whether installation service is available.

Explain how the customer can verify installation availability based on the product model and delivery location.

# Customer:
"Is free installation available for my washing machine?"
```

**Output:**
```text
Installation availability depends on the washing machine model, brand, and delivery location. Please check the product description or order details for installation information. You can also contact customer support with your product model and delivery location to confirm whether free installation is available.
```

### 6. Step-by-Step Prompting

**Prompt:**
```text
A customer reports that their online payment was successful, but the order confirmation was not received.

Guide the customer using the following steps:

1. Acknowledge the customer's problem.
2. Ask them to check their order history.
3. Suggest verifying the payment transaction.
4. Explain how to contact payment support.
5. Refer the issue to a human representative if necessary.

Use simple and polite language.

# Customer:
"My money was deducted, but I did not receive an order confirmation."
```

**Output:**
```text
I'm sorry for the inconvenience. Please follow these steps:

1. Check the 'My Orders' section to see whether the order has been created.
2. Verify the payment status using your bank or payment application.
3. Keep the transaction reference number available.
4. Contact the store's payment support team through the authorised channel.

If the payment was successful but the order is still not confirmed, our support team can investigate the issue and assist you.
```

## Analysis

| Evaluation Criteria | Observation |
|---|---|
| Relevance | Responses address different retail customer enquiries. |
| Clarity | Instructions are simple and easy to understand. |
| Accuracy | The chatbot avoids providing unverified product, payment, and order information. |
| Politeness | Responses maintain a friendly and professional tone. |
| Structure | Examples and numbered steps improve readability. |
| Customer Satisfaction | Provides useful guidance for different customer issues. |
| Escalation | Complex issues are referred to human support representatives. |

Different prompting techniques help the chatbot handle customer enquiries effectively. Zero-shot prompting handles direct questions; one-shot prompting demonstrates a single example; few-shot prompting provides multiple examples; role-based prompting defines the chatbot's behaviour; contextual prompting provides background information; and step-by-step prompting divides complex tasks into manageable stages.

## Result

Thus, an AI-powered retail customer support chatbot was designed using six different AI prompting techniques. The chatbot successfully generated responses for product enquiries, order tracking, payment issues, returns, and exchanges. The experiment demonstrates that effective prompt engineering improves the relevance, clarity, accuracy, and organisation of customer support responses, thereby improving the overall customer experience.
