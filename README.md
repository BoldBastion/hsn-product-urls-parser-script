[Hsn Product Urls Parser Script](https://apify.com/hello.datawizards/hsn-product-urls-parser-script?fpr=data)

# 📦 HSN Product Urls Parser Script · Apify Actor

Extract **detailed product information** from HSN listings using structured JSON – perfect for e-commerce monitoring, competitor analysis, or resale insights.
Built and maintained by [DataWizards](https://linkedin.com/in/data-wizards-aa8080342).

---

## 📌 What Is `HSN Product Urls Parser Script`?

The `HSN Product Urls Parser Script` Apify Actor allows you to **scrape rich product data from HSN product pages**. This actor collects essential details including product name, price, styles, sizes, images, video thumbnails, descriptions, features, and more – all in a clean JSON format.
It’s ideal for e-commerce businesses, resellers, researchers, and data analysts who want **automated and reliable product data extraction**.

---

## 🧠 Key Features

- ✅ Extracts **product title, images, video thumbnail, price, and payment options**
- ✅ Collects **sizes, styles, and color variations**
- ✅ Includes **detailed product information, features, and descriptions**
- ✅ Supports multiple product URLs at once
- ✅ Proxy support via Apify Proxy (including **RESIDENTIAL IPs**)
- ✅ Fast, scalable, and easy to integrate into analytics or inventory systems

---

## 🛠️ Input Schema

Example of how to use the actor:

```
{
  "urls": [
    "https://www.hsn.com/products/dg2-legacy-stretch-denim-comfort-waist-bootcut-or-jeggi/10094477"
  ],
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"]
  }
}
```

### 🔐 Proxy Configuration

- **useApifyProxy**: Set to `true` (required)
- **apifyProxyGroups**: Use `"RESIDENTIAL"` for high-quality results and reduced blocking

---

## 📤 Output Example

```
[
  {
    "URL": "https://www.hsn.com/products/dg2-legacy-stretch-denim-comfort-waist-bootcut-or-jeggi/10094477",
    "name": "DG2 Legacy Stretch Denim Comfort Waist Bootcut or Jegging",
    "image_urls": [
      "https://i02.hsncdn.com/is/image/HomeShoppingNetwork/rocs1200/dg2-by-diane-gilman-legacy-stretch-denim-comfort-waist--d-20251125140214523~915835.jpg",
      "https://i01.hsncdn.com/is/image/HomeShoppingNetwork/rocs1200/dg2-by-diane-gilman-legacy-stretch-denim-comfort-waist--d-20251125144737697~915835_alt1.jpg"
    ],
    "video thumbnail_url": "https://cf-images.us-east-1.prod.boltdns.net/v1/static/6415844676001/a182a495-836f-4bef-9aea-9e3d5d690e9d/1f966bcc-1f44-48dc-8970-677569d0ae14/1280x720/match/image.jpg?v=63900054779",
    "buy more at": "For more info or to Buy Now: http://www.hsn.com/products/dg2-legacy-stretch-denim-comfort-waist-bootcut-or-jeggi/10094477",
    "upload_date": "11/29/2025 11:12:59 PM",
    "price(USD)": "44.95",
    "payment method": "FlexPay",
    "style": ["Jegging", "Bootcut"],
    "size type": ["Petite", "Regular", "Tall", "Plus Tall", "P/XXS", "P/XS", "P/S", "P/M", "XXS", "XS", "S", "M", "T/XXS", "T/XS", "T/S", "T/M", "T/L", "T/3X"],
    "product discription 2": "Fit Guide - Fit by Waist and Hip:",
    "product discription 2 text": "Garment is sized by the waist and hip measurements. If your waist and hip correspond to 2 different sizes, choose the larger size from the HSN Size Chart.",
    "product info": {
      "Color Choices": "Black, Chambray, Dark Purple or Indigo",
      "Fabrication": "Legacy stretch woven denim",
      "Waist": "Pull-on bootcut jean",
      "Design Features": "Extra-wide flat encased elastic comfort waistband",
      "Pockets": "Slightly below natural waist",
      "Leg Type": "Faux front fly stitching",
      "Length": "Classic 5-pocket jean style with metal rivets",
      "Fit": "XS-XL; 1X-3X (Average, Petite or Tall)",
      "Content": "Approx. 31\"L (average); 28\"L (petite); 34\"L (tall)",
      "Care": "Semi-Fitted: Somewhat close to the body, but cut for ease of movement and fabric drape",
      "Country of Origin": "68% cotton, 30% polyester, 2% spandex (Black); 70% cotton, 27% polyester, 3% spandex (Chambray & Indigo); 98% cotton, 2% spandex (Dark Purple)"
    },
    "features": [
      "Hybrid between virtual stretch denim and new classic stretch denim fabrications",
      "Substantial weight on par with Lux Touch Denim",
      "Updated twill weave with smooth surface and slight vertical slub",
      "4-inches of stretch, great snap back and recovery",
      "Soft, flexible stretch for comfort during all-day wear"
    ]
  }
]
```

---

## 🚀 Use Cases

- 🛍️ **Reseller Market Research** – Monitor HSN pricing, styles, and availability
- 📈 **Competitor Analysis** – Track new releases and features
- 🤖 **E-commerce Automation** – Integrate into pricing, inventory, or recommendation systems
- 📊 **Data Aggregation** – Build dashboards and analytics from HSN product data

---

## ✅ Best Practices

- Use **residential proxies** for large-scale scraping to avoid IP blocks
- Always validate input URLs to prevent scraping errors
- Avoid excessive frequent calls to maintain consistent data extraction

---

## 🤝 Support

Need custom fields, simplified outputs, or integration help?
**DataWizards are here for you!**

📩 Email: [hello.datawizard@gmail.com](mailto:hello.datawizard@gmail.com)
✉️ **Subject**: `HSN Product Urls Parser Actor – Support Request`
🔗 Connect: [linkedin.com/in/data-wizards-aa8080342](https://linkedin.com/in/data-wizards-aa8080342)

---

## 🧰 Need Something More?

Whether it’s building custom scrapers, simplifying outputs, or integration support – we’ve got your back.
💡 *DataWizards = Smart, fast, and scalable data extraction.*

---

## 💬 Feedback & Bugs

Found a bug or want a new feature?
📧 Email: `hello.datawizard@gmail.com`
🛠️ **Subject**: `Bug Report – HSN Product Urls Parser Actor`
Or open an issue directly on [Apify](https://apify.com/).

---

### 🏁 Start scraping smarter with `HSN Product Urls Parser Script` — extract HSN product data quickly and efficiently.