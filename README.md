[Domain Urls Parser Script](https://apify.com/hello.datawizards/domain-urls-parser-script?fpr=data)

---

# 🏡 Domain-Urls · Apify Actor

Extract **comprehensive Australian real estate property data** from Domain.com.au listing URLs in clean, structured JSON.
Perfect for **property analytics, market research, investment analysis, and automation workflows**.

Built and maintained by **[DataWizards](https://linkedin.com/in/data-wizards-aa8080342)**.

---

## 📌 What Is `Domain-Urls`?

`Domain-Urls` is a powerful Apify Actor designed to **scrape detailed property listing information from Domain.com.au** using individual property URLs.

The actor removes the need for manual browsing and delivers **deep, analysis-ready real estate intelligence**, including property details, media assets, agent & agency info, neighbourhood insights, school catchments, and FAQs.

Ideal for **developers, data analysts, proptech companies, investors, and researchers**.

---

## 🧠 Key Features

- ✅ **Rich Property Data Extraction** (price, address, type, size)
- ✅ Bedrooms, bathrooms, parking & land size
- ✅ High-resolution **image URLs**, videos & floor plans
- ✅ Agent & agency details (email, phone, profile, logo)
- ✅ School catchment zones & distances
- ✅ Neighbourhood demographic insights
- ✅ Google static **map link**
- ✅ Property FAQs & full description
- ✅ Clean, structured **JSON output**
- ✅ Apify Proxy support (**RESIDENTIAL IPs** recommended)

---

## 🛠️ Input Schema

Configure the actor using the following input:

```
{
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"]
  }
}
```

### 🔐 Proxy Configuration

- **useApifyProxy**: `true` (required)
- **apifyProxyGroups**: Use `"RESIDENTIAL"` for higher success rates and reduced blocking

---

## 📤 Output Example

The actor returns a structured JSON array like this:

```
[
  {
    "URL": "https://www.domain.com.au/162-erith-street-bundanoon-nsw-2578-2020391173",
    "Title": "162 Erith Street, Bundanoon NSW 2578 | Domain",
    "Price": "Price Guide $1,250,000 to $1,350,000",
    "Address": "162 Erith Street, Bundanoon NSW 2578",
    "Bedroom": 3,
    "Bathroom": 2,
    "Car Parking": 2,
    "Land Size": "1227.0 sqm",
    "Property Type": "House",
    "Published Date": "2025-11-03T11:25:36.000",
    "Images URL": ["https://bucket-api.domain.com.au/..."],
    "Agency Name": "First National Real Estate Bowral",
    "Agent Name": "Nanette Phillips"
  }
]
```

---

## 📊 Extracted Data Coverage

### 🏠 Property Information

- Listing URL & title
- Price guide
- Address & property type
- Bedrooms, bathrooms, parking
- Internal area & land size
- Published date & headline

### 🖼️ Media Assets

- Property images (all resolutions)
- Total photo, video & floor plan counts

### 👩‍💼 Agent & Agency Details

- Agent name, email & phone numbers
- Agent profile & photo
- Agency name, website & logo

### 🏫 Local & Neighbourhood Insights

- School catchment zones
- Distance, education level & type
- Neighbourhood age, ownership & residency stats

### 📍 Additional Insights

- Google static map link
- Property FAQs
- Long-form property description

---

## 🚀 Use Cases

- 🏘️ **Real Estate Market Research** – Analyze prices, property types & locations
- 📈 **Investment Analysis** – Compare neighbourhoods and demographics
- 🧠 **PropTech Platforms** – Feed CRMs, dashboards & analytics tools
- 🤖 **Automation Pipelines** – Sync listings into internal systems
- 📊 **Academic & Commercial Research** – Build structured housing datasets

---

## ✅ Best Practices

- Always use **RESIDENTIAL proxies** for reliable scraping
- Ensure the input URLs are valid Domain.com.au property pages
- Avoid excessive rapid requests to reduce throttling
- Store large media files externally when processing at scale
- Regularly validate extracted fields for downstream analytics

---

## 🤝 Support

Need **custom fields**, **simplified output**, or **integration help**?

**DataWizards are always ready for you.**

📩 Email: **[hello.datawizard@gmail.com](mailto:hello.datawizard@gmail.com)**
✉️ **Subject**: `Domain-Urls Actor – Custom Support`

🔗 LinkedIn: [https://linkedin.com/in/data-wizards-aa8080342](https://linkedin.com/in/data-wizards-aa8080342)

---

## 🧰 Need Changes or Enhancements?

If you want:

- Custom or reduced datasets
- Additional property attributes
- Performance optimization
- Format changes (CSV, minimal JSON, etc.)

👉 **Just reach out — DataWizards are always ready for you.**

---

## 🐞 Feedback & Bug Reports

Found a bug or want a new feature?

📧 Email: **[hello.datawizard@gmail.com](mailto:hello.datawizard@gmail.com)**
🛠️ **Subject**: `Bug Report – Domain-Urls Actor`

Or report directly via Apify.

---

 

### 🏁 Start extracting Australian real estate data the smart way with **Domain-Urls** — accurate, scalable, and built for professionals.

---