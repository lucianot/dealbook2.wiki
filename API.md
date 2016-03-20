__Company__

GET /1/company/[company_id]

* Required permission: read
* Arguments: none
  
````  
    { 
      "object": "company",
      "id": "42",
      "name": "Magnetis",
      "description": "Magnetis is the best online advisor ever",
      "logo": "/companies/42/logo.png",
      "website": "magnetis.com.br",
      "social_links": [ 
        "twitter.com/@magnetis" 
      ],
      "deals": [ 
        { 
          "id": "1234", 
          "date": "2015-08-01",
          "type": "raised funds",
          "series": "seed",
          "investors": [ 
            "Monashees",
            "Redpoint e.ventures",
            "500Startups"
          ],
          "currency": "BRL",
          "amount": 3_000_000
        } 
      ],
      "markets": [
        "financial services",
        "advisor"
      ],
      "locations": [
        "São Paulo, Brazil"
      ],
      "people": [
        {
          "id": "1",
          "name": "Luciano Tavares",
          "role": "CEO",
          "image": "/people/1/mug.png"
        },
        {
          "id": "2",
          "name": "Fabiano Beselga",
          "role": "CTO",
          "image": "/people/2/mug.png"
        }
      ],
      "created": {
        "time": "2016-01-01 12:20:00",
        "user_id: 42,
        "name": "Diego Gomes",
        "image": "/people/42/mug.png"
      },
      "verified": {
        "time": "2016-01-02 12:20:00",
        "user_id": "42",
        "name": "Diego Gomes",
        "image": "/people/42/mug.png"
      }
    }
````

POST /1/companies

* Required permission: write
* Arguments:
  - `name` (required): a string with a length from `1` to `16384`
  - `description` (optional): a string with a length from `1` to `16384`
  - `website`(optional): a string with a length from `1` to `16384`
