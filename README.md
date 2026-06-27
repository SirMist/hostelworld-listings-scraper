[Hostelworld Listings Scraper](https://apify.com/easyapi/hostelworld-listings-scraper?fpr=data)

# Hostelworld Scraper 🏨

Extract comprehensive hostel data from Hostelworld.com, including detailed property information, pricing, ratings, facilities, and more.

## 🎯 Use Cases

- Monitor hostel prices and availability
- Analyze accommodation market trends
- Compare hostel facilities and services
- Track property ratings and reviews
- Research travel destinations
- Build price comparison platforms

## ✨ Features

- 🔍 Scrapes detailed hostel information from search results
- 💰 Captures current pricing and promotional offers
- ⭐ Extracts comprehensive rating breakdowns
- 📍 Includes precise location data and address details
- 🛏️ Lists all available room types (both dorms and private rooms)
- 🏷️ Provides detailed facility categorization
- 🎫 Includes cancellation policy information
- 🌐 Supports multiple search URLs
- ⚡ Fast and efficient data collection
- 🤖 Built-in proxy rotation and anti-blocking measures

## 🔢 Output Data

Each result includes:

- Property identification and basic info
- Star rating and guest ratings
- Detailed rating breakdown (security, location, staff, etc.)
- Precise geolocation and address
- Property type and status
- Comprehensive overview
- Current pricing for different room types
- Available rooms categorization (dorms/private)
- Categorized facilities list
- Cancellation policy details

## 💡 Input Parameters

- `searchUrls`: Array of Hostelworld search URLs to scrape
- `maxItems`: Maximum number of items to scrape (optional)
- `proxyConfiguration`: Proxy settings (optional)

## 📊 Output Example

### Input Example

A full explanation of an input example in JSON.

```
{
    "searchUrls": [
        "https://www.hostelworld.com/pwa/wds/s?q=Tokyo,%20Japan&country=Tokyo&city=Tokyo&type=city&id=452&from=2025-03-04&to=2025-03-07&guests=2&page=1"
    ],
    "maxItems": 50
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "searchUrl": "https://www.hostelworld.com/pwa/wds/s?q=Tokyo,%20Japan&country=Tokyo&city=Tokyo&type=city&id=452&from=2025-03-04&to=2025-03-07&guests=2&page=1",
        "id": 265421,
        "name": "UNPLAN Kagurazaka",
        "starRating": 0,
        "overallRating": {
            "overall": 93,
            "numberOfRatings": "1294"
        },
        "ratingBreakdown": {
            "ratingsCount": 68,
            "security": 96,
            "location": 92,
            "staff": 95,
            "fun": 84,
            "clean": 96,
            "facilities": 95,
            "value": 91,
            "average": 93
        },
        "location": {
            "latitude": 35.7050654,
            "longitude": 139.7313228,
            "address1": "23-1 Tenjin-cho",
            "address2": "Shinjuku-ku",
            "district": "Shinjuku City",
            "districts": [
                "Shinjuku City"
            ]
        },
        "propertyInfo": {
            "type": "HOSTEL",
            "isNew": false,
            "isPromoted": true,
            "isFeatured": false,
            "overview": "About UNPLAN Kagurazaka:\r\n\r\nLocated in the heart of Kagurazaka, our hostel brings to you a space where anyone can sit back and relax, whether you are new to, revisiting, or residing in Japan.\r\n\r\nLovers of travel, the overseas, and Japan.\r\nTo those who cherish once-in-a-lifetime encounters, and those who prefer “journeys” to “travel,” why not give the “UNPLAN” experience a try?\r\n\r\nAbout the Lounge:\r\nOur lounge on the 1st floor is open all day from 08:00. It is not restricted to our hostel guests, so anyone is welcome to come in and have a drink at our café. \r\nGather by UNPLAN: 8:00~18:00 (L.O. 17:30)\r\nKoyoino Parfait: 18:30~23:00 (L.O. 22:00)\r\n\r\n- About the Rooms:\r\nAt UNPLAN, we have four different types of rooms, including dormitories and private rooms. Our dormitory beds, while compact, pay attention to detail, providing the most comfortable sleeping experience even in a minimum amount of space. Our private rooms provide the same amount of comfort as your bedroom at home. Attached to these rooms are terraces with a view of the Tokyo Sky Tree.\r\n\r\n- Location\r\nKagurazaka station is conveniently located in the center of Tokyo taking you to:\r\n- 15 minutes to Tokyo Station\r\n- 20 minutes to Shinjuku\r\n- 18 minutes to Roppongi\r\n- 20 minutes to Shibuya and Harajuku\r\n- 20 minutes to Asakusa\r\n- 20 minutes to Ueno\r\n\r\nJR Iidabashi station is also in walking distance.\r\n\r\nLimited Offer from January 30 ~ February 28\r\nShuttle Service Between Narita Airport and UNPLAN \r\nURL : https://airport-shuttle.jp/pages/unplan-kagurazaka"
        },
        "pricing": {
            "lowestPricePerNight": {
                "value": "229.70",
                "currency": "CNY"
            },
            "lowestPrivatePricePerNight": null,
            "lowestDormPricePerNight": {
                "value": "229.70",
                "currency": "CNY"
            },
            "lowestAveragePricePerNight": {
                "value": "281.76",
                "currency": "CNY",
                "promotions": {
                    "promotionsIds": [
                        10205
                    ],
                    "totalDiscount": "5.00"
                },
                "original": "296.59"
            }
        },
        "rooms": {
            "privates": [],
            "dorms": [
                {
                    "id": 490167,
                    "name": "Basic 40 Bed Mixed Dorm",
                    "capacity": "40",
                    "type": "Mixed Dorm",
                    "ensuite": false,
                    "grade": "Basic",
                    "averagePrice": {
                        "value": "296.59",
                        "currency": "CNY"
                    }
                }
            ]
        },
        "facilities": [
            {
                "category": "Free",
                "items": [
                    "Free Breakfast",
                    "Free City Maps",
                    "Free WiFi",
                    "Free Internet Access",
                    "Free Luggage Storage"
                ]
            },
            {
                "category": "General",
                "items": [
                    "Bicycle Parking",
                    "Adaptors"
                ]
            },
            {
                "category": "Services",
                "items": [
                    "Luggage Storage",
                    "24 Hour Reception",
                    "Shuttle Bus",
                    "Reception (limited hours)"
                ]
            },
            {
                "category": "Entertainment",
                "items": [
                    "Internet Access",
                    "Book Exchange",
                    "Board Games",
                    "Wi-Fi"
                ]
            },
            {
                "category": "Food & Drinks",
                "items": [
                    "Restaurant",
                    "Bar",
                    "Meals Available",
                    "Vending Machines",
                    "Cafe",
                    "Tea & Coffee Making Facilities"
                ]
            },
            {
                "category": "Laundry",
                "items": [
                    "Laundry Facilities",
                    "Dryer",
                    "Iron / Ironing Board",
                    "Washing Machine",
                    "Free Iron / Ironing Board"
                ]
            },
            {
                "category": "Bedroom",
                "items": [
                    "Linen Included",
                    "Air Conditioning",
                    "Reading Light",
                    "Hair Dryers",
                    "Charging Plugs"
                ]
            },
            {
                "category": "Available for a Fee",
                "items": [
                    "Towels for hire"
                ]
            },
            {
                "category": "Social Areas",
                "items": [
                    "Common Room"
                ]
            },
            {
                "category": "Accessibility",
                "items": [
                    "Elevator"
                ]
            },
            {
                "category": "Wellness",
                "items": [
                    "Hot Showers"
                ]
            },
            {
                "category": "Kitchen",
                "items": [
                    "Self-Catering Facilities",
                    "Cooker",
                    "Fridge/Freezer",
                    "Utensils",
                    "Microwave",
                    "Kettle",
                    "Pots and Pans",
                    "Sink",
                    "Toaster"
                ]
            },
            {
                "category": "Outdoors",
                "items": [
                    "Outdoor Terrace",
                    "Rooftop"
                ]
            },
            {
                "category": "Safety & Security",
                "items": [
                    "24 Hour Security",
                    "Safe Deposit Box",
                    "Fire Extinguishers",
                    "First Aid Kits",
                    "Smoke Alarms",
                    "Smoke Detector"
                ]
            }
        ],
        "cancellation": {
            "freeCancellationAvailable": false,
            "freeCancellationAvailableUntil": "2025-02-27T23:59:59+09:00",
            "policy": {
                "label": "Free Cancellation rates",
                "description": "If you cancel your booking before ##FREECANCELLATIONBEFOREDATE## (##FREECANCELLATIONUNTILTZABBR##) your deposit will be refunded to your payment card. If you cancel after ##FREECANCELLATIONBEFOREDATE## (##FREECANCELLATIONUNTILTZABBR##) or in the event of a no-show, your deposit will not be refunded and the total of the first night's accommodation will be charged to your payment card, unless otherwise stated (see 'Things to Note' information). Please note that cancellations must be made directly within your booking in My Account."
            }
        }
    },
    ...
]
```

## Related Actors

- 🏨 [Hostelworld Reviews Scraper](https://apify.com/easyapi/hostelworld-reviews-scraper) - Extract detailed hostel reviews and ratings with comprehensive insights into traveler experiences
- 🏨 [Hotels.com Scraper](https://apify.com/easyapi/hotels-com-scraper) - Scrape detailed hotel listings including prices, ratings, amenities, and images
- 🏨 [Hotels.com Review Scraper](https://apify.com/easyapi/hotels-com-review-scraper) - Extract detailed hotel reviews including ratings, review text, and management responses
- 🏨 [Hotels.com Image Scraper](https://apify.com/easyapi/hotels-com-image-scraper) - Scrape high-quality hotel images and their descriptions from property pages
- 🏨 [Booking Search Scraper](https://apify.com/easyapi/booking-search-scraper) - Extract comprehensive hotel information from Booking.com search results
- 🏨 [Booking Reviews Scraper](https://apify.com/easyapi/booking-reviews-scraper) - Get detailed guest reviews, ratings, and booking information from hotel pages
- 🏠 [VRBO Property Listing Scraper](https://apify.com/easyapi/vrbo-property-listing-scraper) - Scrape vacation rental listings with detailed information and amenities
- 🏠 [Realtor.com Scraper](https://apify.com/easyapi/realtor-com-scraper) - Extract detailed property listings including prices and location details
- 🏠 [Rightmove Property Search Scraper](https://apify.com/easyapi/rightmove-property-search-scraper) - Scrape comprehensive property data from the UK's leading property website
- 🔍 [Article Content Extractor](https://apify.com/easyapi/article-content-extractor) - Extract clean content and metadata from any web page
- 📊 [URL Metadata Crawler](https://apify.com/easyapi/url-metadata-crawler) - Extract comprehensive metadata from web pages including meta tags and Open Graph data
- 🛍️ [Price Monitoring API](https://apify.com/easyapi/price-monitoring-api) - Monitor and track price changes across multiple e-commerce platforms
- 📄 [Text Sentiment Analysis](https://apify.com/easyapi/text-sentiment-analysis) - Analyze sentiment in text content with detailed breakdown of positive/negative/neutral tones
- 🔍 [Keyword Discovery Tool](https://apify.com/easyapi/keyword-discovery-tool) - Discover new keyword ideas and uncover valuable search insights
- 🌍 [Public Holidays API](https://apify.com/easyapi/public-holidays-api) - Access holiday data from over 100 countries for travel planning