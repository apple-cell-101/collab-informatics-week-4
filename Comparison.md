# Week 4: XML vs JSON comparison

"# Week 4: XML vs JSON comparison
 
Team members: Shubhekshya SHakya, Thoon Rati Tun, [Student C]
 
## 1. Identifiers and status
 
How does each format store a patient's `id` and `status`?
 
- XML: Stores the patient's id and status as attributes inside the opening patient tag, such as `<patient id="P-101" status="critical">`.
- JSON: Stores the patient's id and status as key-value pairs inside a patient object, such as `"id": "P-101"` and `"status": "critical"`.
 
## 2. Lists
 
How does each format store Amina Noor's list of allergies?
 
- XML: Stores allergies as separate `<allergy>` child elements inside an `<allergies>` parent element.
- JSON: Stores allergies as an array of strings, such as `"allergies": ["penicillin", "latex"]`.
 
## 3. Size
 
Copy the numbers from the XML vs JSON size panel on your live site.
 
- patients.xml: ___ characters
- patients.json: ___ characters
- patients.json minified: ___ characters
 
Why is the indented JSON file larger than the minified version, and which one would a web API usually send?
 
The indented JSON file contains additional spaces, indentation, and line breaks to make it easier for humans to read. Minified JSON removes unnecessary whitespace without changing the data. A web API usually sends minified JSON because it reduces the amount of data transferred over the network.
 
## 4. Special characters
 
In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string?
 
JSON allows the ampersand (&) to be written directly without escaping. Therefore, "Sepsis & dehydration" is valid in JSON.
 
Double quotation marks, backslashes, and control characters must be escaped inside JSON strings. Examples include:
 
- Double quotation mark: `\"`
- Backslash: `\\`
- Newline: `\n`
- Tab: `\t`
- Carriage return: `\r`
 
## 5. Each student explains one nested value
 
Write the full path from the top of `patients.json` to one nested value, and the value it returns.
 
| Student | Path | Value |
| --- | --- | --- |
| Student A | `clinic.patients[0].contact.phone` | `"555-0142"` |
| Student B | `clinic.patients[0].contact.preferredLanguage` | `"Thai"` |
| Student C | `clinic.patients[0].observations[0].value` | `118` |
 
## 6. Which format would you choose?
 
Our team would choose JSON for modern web applications and REST APIs because it is lightweight, easy to read, and simple to process using JavaScript. We would choose XML when working with legacy healthcare systems or systems that require XML schemas, namespaces, and structured document validation.
"