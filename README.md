# Kamernet Scraper

![banner](https://lexis-solutions-apify.fra1.cdn.digitaloceanspaces.com/banners/kamernet-nl.png)

👋 Welcome to the Kamernet Scraper, an actor designed to help you gather rental listings from Kamernet.nl! With this actor, you can easily search for rooms, studios, and apartments in the Netherlands.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-yiaEvoFbMuDNtwNul-axkwlp4JRn-kamernet1.png" alt="Kamernet Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/kamernet-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


## Introduction

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.21` |
| **Last Update** | Nov 30, 2025 |

---



The Kamernet Scraper is a web scraping tool designed to extract rental listings from Kamernet.nl. It was created to make it easier for students, young professionals, and housing market researchers to find and analyze available accommodations in the Netherlands.

## Use Cases

Here are some typical scenarios in which the Kamernet Scraper can be useful:

- **Students** can use the scraper to find available rooms and student housing in Dutch cities
- **Young Professionals** can use the scraper to monitor studio and apartment listings
- **Researchers** can use the scraper to gather data on rental trends and analyze the Dutch housing market
- **Property Managers** can use the scraper to stay informed about market rates and competition

## Input 📥

To use this actor, you need to provide the following input:

- Field: **startUrls**
  - Type: array
  - Required: No
  - Description: URLs to start with
  - Example: `[{"url": "https://kamernet.nl/huren/kamer-utrecht?listingTypes=1&maxRent=4&minSize=8&pageNo=1"}]`
- Field: **location**
  - Type: string
  - Required: No
  - Description: Location
  - Default: "Utrecht"
- Field: **radius**
  - Type: string
  - Required: No
  - Description: Search radius from location
  - Options: "+0 km", "+1 km", "+2 km", "+5 km", "+10 km", "+20 km"
- Field: **listingType**
  - Type: string
  - Required: No
  - Description: Type of property
  - Options: "Kamer", "Appartement", "Studio", "Anti Kraak", "Studentenwoning"
- Field: **maxRent**
  - Type: string
  - Required: No
  - Description: Maximum rental price
  - Options: Range from €100 to €6000 in various increments
- Field: **minSize**
  - Type: string
  - Required: No
  - Description: Minimum size in m²
  - Options: Range from 6m² to 100m²
- Field: **sort**
  - Type: string
  - Required: No
  - Description: Sort order for results
  - Options: "Nieuwste eerst", "Laagste prijs", "Hoogste prijs", "Oppervlakte", "Snelst beschikbaar"
- Field: **maxItems**
  - Type: integer
  - Required: Yes
  - Description: Maximum number of items that will be extracted
  - Default: 10
- Field: **proxyConfiguration**
  - Type: object
  - Required: No
  - Description: Your proxy configuration from Apify
  - Default: `{"useApifyProxy": false, "apifyProxyGroups": []}`
- Field: **debugMode**
  - Type: boolean
  - Required: No
  - Description: Activate to see detailed logs
  - Default: false

## Output 📤

An example output looks like this:

```json
[
  {
    "id": 2288787,
    "englishTitle": " Bosch en Duin kamer nabij soest/zeist",
    "dutchTitle": " Bosch en Duin kamer nabij soest/zeist",
    "url": "https://kamernet.nl/huren/kamer-bosch-en-duin/biltseweg/kamer-2288787",
    "englishDescription": "Ik ben op zoek een bewoner voor een kamer  in Bosch en Duin...",
    "landlordDisplayName": "Marcel",
    "landlordUserId": 1091283,
    "listingTypeId": 1,
    "listingType": "kamer",
    "city": "Bosch en Duin",
    "street": "Biltseweg",
    "createDate": "2025-03-06T13:37:38.013",
    "surfaceArea": 54,
    "image": [
      "https://resources.kamernet.nl/image/b642e203-956a-457e-905a-85a0889e06ec"
    ],
    "postalCode": "3735MD",
    "postalCodeLat": 52.122418,
    "postalCodeLong": 5.238311,
    "availabilityStartDate": "2025-03-06T00:00:00",
    "rentalPrice": 300,
    "agencyFee": null,
    "agencyFeeDescriptionNL": null,
    "agencyFeeDescriptionEN": null,
    "deposit": 300,
    "totalRentalPrice": 300,
    "houseNumber": "6",
    "houseNumberAddition": null,
    "publishDate": "2025-03-06T13:44:29.17",
    "viewingDate": null,
    "isLandlordOBPBankVerified": false,
    "isLandlordOBPIDVerified": false,
    "numOfBedrooms": null,
    "numOfRooms": null,
    "moveUpDate": null,
    "freeMoveUpDate": null,
    "reactForFreeStartDate": null,
    "isReferral": false,
    "isStudentHouseListing": false,
    "isNewAdvert": false,
    "isReactionMessageAlreadySent": false,
    "isMovedUp": false,
    "isStudentAssociationMember": null,
    "isStudyAssociationMember": null,
    "availabilityEndDate": null,
    "candidatePetsAllowed": false,
    "candidateSmokingAllowed": false,
    "isRegistrationAllowed": null,
    "isTopAdvert": false,
    "topAdvertStartDate": null,
    "topAdvertEndDate": null,
    "isActive": true,
    "isBlocked": false,
    "utilitiesIncluded": true,
    "isPreviewMode": false,
    "candidateMinAgeId": 24,
    "candidateMaxAgeId": 33
  }
]
```

## How many listings can the Kamernet Scraper extract?

The Kamernet Scraper uses pagination to extract all rental listings from Kamernet.nl. You can control the number of listings to scrape by setting the `maxItems` input parameter. If you don't set the `maxItems` parameter, the scraper will extract all available listings that match your search criteria.

## Why use the Kamernet Scraper?

- ⚡️ **Fast** - The scraper is fast and efficient, allowing you to scrape rental listings in a programmatic way.

- 🤙 **Easy to use** - The scraper is easy to use and requires no coding knowledge. All you need to do is input your search criteria and the scraper will do the rest.

- ☑️ **Well-Maintained** - The scraper is maintained by the Lexis Solutions team, ensuring that it is always up-to-date and working properly.

## FAQ 💬

- **What is Kamernet?**

  Kamernet is the Netherlands' largest platform for room, studio, and apartment rentals, primarily targeting students and young professionals. It connects tenants with landlords and property managers across Dutch cities.

- **How can I find rentals on Kamernet?**

  You can find rentals on Kamernet by visiting the website and using the search function to look for accommodations that match your criteria. The Kamernet scraper automates this process by extracting listings based on your specified input.

- **Can I use the Kamernet scraper to apply for rentals?**

  No, the Kamernet scraper is intended for data extraction and analysis purposes only. It should not be used to apply for rentals or otherwise interact with Kamernet's website.

- **What types of properties can the Kamernet scraper find?**

  The Kamernet scraper can find any type of rental property listed on Kamernet.nl, including:

  - Rooms in shared houses
  - Studios
  - Apartments
  - Student housing
  - Short-term and long-term rentals

- **What if the website changes?**

  It is possible that changes to the website's structure or code may break the scraper. In this case, the scraper will need to be updated to reflect the changes in order to continue working properly. It is important to regularly monitor the website for any changes that may impact the scraper's functionality and update it as needed.

## Need to scrape other rental platforms?

Here are some other rental platform scrapers you might find useful:

- Switzerland 🇨🇭

  - [Flatfox](https://apify.com/lexis-solutions/flatfox-ch-properties-scraper)

- Denmark 🇩🇰

  - [Boligsiden](https://apify.com/lexis-solutions/boligsiden-dk-scraper)

- Sweden 🇸🇪

  - [Hemnet](https://apify.com/lexis-solutions/hemnet-se-scraper)

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

Image Credit: https://kamernet.nl
