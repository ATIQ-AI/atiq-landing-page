## 🧭 Goal

Create a **legally safe, minimal privacy policy** that:

* Satisfies Google Play’s review rules
* Protects you from liability
* Builds trust with early users

We’ll craft it for **your current food-logging MVP**, which:

* Uses the **camera** to take pictures of food
* Sends those images to your backend (`api.atiqai.com`) for analysis
* Stores results temporarily (and soon user logs)
* Has no authentication yet

---

## ✅ Legally Required Clauses (Must-Have for Google Play)

### **1. Data Collection**

Clearly state:

* What you collect
* Why you collect it
* Whether it’s stored or shared

Example:

> ATIQ collects images of meals that users voluntarily capture using the app’s camera.
> These images are securely transmitted to ATIQ’s servers for food recognition and calorie estimation.
> ATIQ does not collect names, email addresses, or other personal identifiers unless explicitly provided in a future version (e.g., user accounts).

---

### **2. Data Usage**

> The collected images are processed to estimate nutritional values.
> Processed data may be stored temporarily to improve model accuracy and service reliability.
> ATIQ does not sell, trade, or share user data with third parties.

---

### **3. Data Security**

> All communication between the app and servers is encrypted using HTTPS.
> Only authorized personnel have access to limited portions of data for debugging and model improvement.

---

### **4. Permissions**

> The app requires access to the device’s camera solely for the purpose of food image capture.
> No other device permissions (e.g., contacts, location) are requested or used.

---

### **5. Children’s Privacy**

> ATIQ is not intended for use by individuals under the age of 13.
> If you believe a child has provided personal information, please contact us for prompt deletion.

---

### **6. Contact**

- For any questions or requests regarding privacy, contact us at: **[info@atiq.ai](mailto:info@atiq.ai)**

---

### **7. Updates to This Policy**

- This policy may be updated as ATIQ evolves.
- Updates will be reflected on this page with a new “Last Updated” date.

---

### **8. Hosting & Link**

Save this policy as a simple HTML page and host it at:
👉 **[https://atiqai.com/privacy](https://atiqai.com/privacy)**

Example `<title>`: *ATIQ Privacy Policy*
Add a “Last Updated: [Month Year]” at the top.

---

## 🧾 Optional But Recommended Clauses (Future-Proof)

Add placeholders for:

* Account data (if you add sign-in later)
* Analytics (if you integrate PostHog, Firebase, etc.)
* Third-party APIs (Nutritionix, CalorieMama)

Just write:

> Future versions of ATIQ may integrate third-party APIs for nutrition databases or analytics.
> Any such integrations will comply with this policy and applicable data-protection laws.

---

## ✅ Quick Legal Safety Checklist

| Risk Area                          | Covered?                 |
| ---------------------------------- | ------------------------ |
| Camera / photo access              | ✅ explicitly mentioned   |
| User data transfer                 | ✅ explained              |
| HTTPS security                     | ✅ stated                 |
| No personal identifiers            | ✅ declared               |
| Contact email for removal          | ✅ added                  |
| Future-proof analytics clause      | ✅ optional               |
| Hosted at real domain (atiqai.com) | ✅ mandatory for approval |

