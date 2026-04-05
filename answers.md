# API Ethics Assignment

## Task 1 — PII Classification and Handling

- full_name → Direct PII → Drop  
  (Directly identifies a person)

- email → Direct PII → Drop  
  (Unique identifier, sensitive)

- date_of_birth → Indirect PII → Mask (convert to age)  
  (Can identify when combined with other data)

- zip_code → Indirect PII → Mask (hide last digits)  
  (Reveals location)

- job_title → Indirect PII → Generalize  
  (Specific roles may identify individuals)

- diagnosis_notes → Sensitive Data → Pseudonymize  
  (Contains health + possible personal info)


---

## Task 2 — Ethical Issues in API Script

### Issue 1: Hardcoded API Key

Problem:  
API key is exposed in the code, which is not secure.

Fix:

```python
import os
API_KEY = os.getenv("API_KEY")

### Issue 2: Excessive Data Collection

Problem:  
Fetching 100 pages may violate API rate limits and collect unnecessary data.

Fix:

```python
import time

for page in range(1, 11):
    response = requests.get(API_URL, params={"page": page})
    time.sleep(1)
