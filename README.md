[Ausscraper](https://apify.com/scrapemind/AusScraper?fpr=data)

# Fast Australian Property Scraper

## 🏠 Overview

This actor scrapes detailed property data from Australia's leading real estate websites. It can extract information from sold, rent, and buy listings including comprehensive property details and property features. **Privacy-compliant**: This actor does not collect personal contact information (phone numbers, emails, or photos).

## ✨ Features

- Scrapes sold, rent, and buy property listings
- Extracts detailed property information including:

- Property details and features
- Price information
- Location data
- Property images
- Agency name and agent name/title (no contact details)
- **Privacy-compliant**: Does not collect phone numbers, emails, or personal photos
- Support for pagination and bulk scraping
- Configurable concurrent requests
- Proxy support
- Clean, structured data output

## 🔧 Input Configuration

| Field | Type | Description |
| --- | --- | --- |
| `startUrls` | array | List of realestate.com.au URLs to scrape |
| `fullScrape` | boolean | Enable to scrape all available pages |
| `Proxy config` | object | Proxy configuration settings |

### Input Example

```
{
    "startUrls": [
        {
            "url": "https://www.realestate.com.au/sold/in-melbourne"
        }
    ],
    "fullScrape": false
}
```

## 📊 Output Structure

The actor outputs detailed property data in JSON format including:

- Property URL and basic details
- Full property features and specifications
- Price information
- Complete address details
- Property images
- Agency name and agent name/title (no personal contact information)
- Listing dates and status

### Example Output

[Example output from original document remains the same]

## 💡 Use Cases

- Real estate market analysis
- Property price tracking
- Investment research
- Competitive analysis
- Market trends monitoring
- Property database building

## 📌 Limitations

- Maximum of 2000 listings per search query
- Rate limiting may apply
- Some property details may be restricted
- Historical data limited to recent sales

## 💬 Support

If you need a custom web scraping solution or have any questions, feel free to [Contact me.](mailto://baqo271@gmail.com), or reach out via [Discord](https://discord.com/users/291943252486127616) Let's discuss how I can help with your data needs!