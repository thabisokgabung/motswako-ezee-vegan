# Motswako Ezee Vegan (`ezeevegan.co.za`)

## About the Brand
**Authentic South African Vegan Cuisine.**



Discover the taste of Africa reimagined through a plant-based lens. At Motswako Ezee Vegan, we celebrate earthy, authentic, and innovative vegan food crafted from locally sourced ingredients. Each dish is a story of South African culture, compassion, and creativity, bringing heritage and conscious living together on your plate.

From handcrafted vegan sauces and spice blends to authentic South African catering services, we deliver flavour and artistry for every occasion.

## Platform & Technical Architecture
`ezeevegan.co.za` operates as a hybrid direct-to-consumer e-commerce storefront and catering lead-generation hub:
- **Retail Storefront:** Built on WordPress (`7.0` / `7.1`) and WooCommerce to sell packaged artisanal condiments, jams, chutneys, and spice blends (including Za'atar Spice, Cajun Spice, Dukkah Spice, Lerotse Ginger Jam, Sweet and Spicy Onion Chutney, Jalapeno Sauce, and Harissa Sauce) with full add-to-cart and checkout functionality.
- **Catering Workflow:** Dedicated event inquiry and booking workflows tailored for plant-based corporate, private, and event catering.
- **Frontend & Performance:** Powered by the lightweight Astra theme and Ultimate Addons for Gutenberg (Spectra), utilizing WebP imagery, `srcset`, Intersection Observer, Priority Hints, and the Speculation Rules API for fast page loads and pre-navigation rendering.
- **Infrastructure & Security:** Hosted locally in South Africa via Xneelo on Apache with Let's Encrypt SSL enforced by default and SPF email authentication.
- **Analytics & SEO:** Instrumented with Google Tag Manager, Google Analytics (GA4), and Google Site Kit, supported by JSON-LD (`Organization` schema and Sitelinks Search Box), Open Graph, Twitter Cards, and canonical URL tags.

## Production Stack Overview
- **CMS:** WordPress 7.x
- **Theme & Builder:** Astra Theme + Ultimate Addons for Gutenberg (Spectra)
- **eCommerce:** WooCommerce (Direct-to-consumer sauces & spice blends)
- **Catering Workflow:** Custom booking/inquiry forms 
- **Hosting & DNS:** Xneelo (South Africa) / Apache / Let's Encrypt SSL
- **Analytics & SEO:** Google Tag Manager, GA4, Google Site Kit, 
