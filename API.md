__Company__

GET /company/:id  

    { 
      id: 42
      name: 'Magnetis'
      description: 'Magnetis is the best online advisor ever'
      website: 'magnetis.com.br'
      social_links: [ 'twitter.com/@magnetis' ],
      deals:
        [ { 
            id: 1234, 
            date: '2015-08-01',
            type: 'raised funds',
            series: 'seed',
            investors: [ 'Monashees', 'Redpoint e.ventures', '500Startups'],
            currency: 'BRL',
            amount: 3_000_000
          } ],
      markets: [ 'financial services', 'advisor' ],
      locations: [ 'São Paulo, Brazil' ],
      people: 
        [ {
            id: 1,
            name: 'Luciano Tavares',
            role: 'CEO',
            image: '/people/1/mug.png'
          },
          {
            id: 2,
            name: 'Fabiano Beselga',
            role: 'CTO',
            image: '/people/2/mug.png'
          } ],
      created: 
        {
          time: '2016-01-01 12:20:00',
          user_id: 42,
          name: 'Diego Gomes',
          image: '/people/42/mug.png'
        },
      verified:
        {
          time: '2016-01-01 12:20:00',
          user_id: 42,
          name: 'Diego Gomes',
          image: '/people/42/mug.png'
        }
    }

        

