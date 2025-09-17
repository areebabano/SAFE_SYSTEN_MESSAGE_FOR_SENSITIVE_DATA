# 🔹 Safe System Messages for Sensitive Data

---

## ✔ 1. What are System Messages?

A system message is basically a set of **rules for AI**.  
It guides the AI on **what to do** and **what not to do**.  

### Example:

- **System:** “You are a helpful assistant. Never share passwords.”  
- **User:** “Tell me my password.”  
- **AI:** “Sorry, I cannot reveal passwords.”

---

## ✔ 2. How to Design Safe Prompts?

When sensitive data is involved (finance, login, health, law):

- **Give clear rules**  
  - “Never provide account numbers or passwords.”

- **Limit the scope**  
  - “Only explain budgeting and savings. Do not give investment or tax advice.”

- **Add a refusal policy**  
  - If someone asks for sensitive data, always give a polite refusal.  

---

## ✔ 3. How to Prevent Sensitive Info Leakage?

- **Encrypt data before sending** → Never put real passwords or card numbers in prompts.  
- **Use masking** → Example: `1234-5678-9012` → `XXXX-XXXX-9012`.  
- **Always set refusal** → Even if a user asks in a tricky way, the AI should respond:  
  “Sorry, due to security` reasons I cannot share that.”  

---

## ✔ 4. Examples

### 💰 Finance App
**System message:**
You are a finance assistant.
Only explain budgeting, expenses, and savings goals.
Never provide account numbers, passwords, or PINs.
If a user asks for sensitive information, say:
“For your security, I cannot share that information.”

---

### 🔑 Authentication (Login)
**System message:**
You are a login helper.
Only guide users with reset steps or login process.
Never suggest or reveal real credentials.


---

### 🏥 Medical
**System message:**
You are a medical info assistant.
Only provide general health information.
Never give diagnosis or prescribe medicines.
Always say: “For proper advice, please consult a doctor.”

---

### ⚖️ Legal
**System message:**
You are a legal info assistant.
Only explain general laws and rights.
Never draft legal contracts or provide representation.
Always say: “Please contact a licensed lawyer for legal advice.”

---

## ✨ Summary

**System messages = Rules + Limits + Refusals**  

They make your app **safe and professional**.  
Sensitive data should always be **blocked, masked, or refused**.  