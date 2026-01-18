# Healthcare Eligibility Pipeline 🚀

**Data Pipeline** – Clean, scalable ETL solution for multi-partner healthcare data.

## 📋 Problem Solved

**Challenge:** Process eligibility files from two partners with **different formats**:

- **Acme Health**  
  `MBI|FNAME|LNAME|DOB|EMAIL|PHONE` (pipe `|` delimited)

- **Better Care**  
  `subscriber_id,first_name,last_name,date_of_birth,email,phone` (comma `,` delimited)

**Solution:** One unified CSV with a standardized schema.

## 📊 Results (Verified Output)

| external_id | first_name | last_name | dob        | email                    | phone        | partner_code |
|-------------|------------|-----------|------------|--------------------------|--------------|--------------|
| 1234567890A | John       | Doe       | 1955-03-15 | `john.doe@email.com`     | 555-123-4567 | ACME         |
| BC-001      | Alice      | Johnson   | 1965-08-10 | `alice.j@test.com`       | 555-222-3333 | BETTERCARE   |


## 🎯 What Makes This Unique

🔥 Not just code — a complete production-ready design

### 1. Zero-Code Scalability

Add Partner #3?  
→ Four lines in config → Done ✅  

- No if/else statements  
- No copy-paste code blocks  

### 2. Battle-Tested Transformations

- Names → Title Case  
  `"JOHN"` → `"John"`

- Dates → ISO-8601  
  `"03/15/1955"` → `"1955-03-15"`

- Emails → Lowercase  
  `"JOHN.DOE@EMAIL.COM"` → `"john.doe@email.com"`

- Phones → Standard format  
  `"5551234567"` → `"555-123-4567"`

- Validation  
  `external_id` is required

## 3. Clean Architecture
The pipeline follows a strict unidirectional flow where configuration dictates behavior across all stages:

**config** → **parser** → **transform** → **validate** → **output** *↑ Single source of truth*

---

## 🧠 Core Innovation

The engine is built on a **Config-Driven Design**. Instead of writing unique scripts for every healthcare partner, the logic is decoupled from the data format.

```python
# ONE config drives EVERYTHING
partner_configs = {
    "acme": {
        "delimiter": "|", 
        "MBI": "external_id", 
        "date_format": "%Y%m%d"
    },
    "bettercare": {
        "delimiter": ",", 
        "subscriber_id": "external_id", 
        "date_format": "%m/%d/%Y"
    }
}

# ONE function processes ALL partners
def process_partner(config):
    # Magic happens here: The logic stays the same, 
    # only the parameters change.
    pass

