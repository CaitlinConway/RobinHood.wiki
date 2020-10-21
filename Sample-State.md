# Sample State

{

    auth: {
        id: 1,
        email: "guest@guest.com",
        balance: "86984.21",
        firstName: "Bob",
        lastName: "Smith"
        watchListId: 1
    }

    stock: {

          owned: [
            {AAPL: 5.2},
            {AMZN: 1.0}
          ],

          watchlist: {
              tickers: [
                  "AAPL",
                  "AMZN",
                  "BABA",
                  "TSLA",
                  "MSFT",
                  "FB",
                  "NFLX",
                  "DIS"
              ]
          }

          news: [
            {
               category: "business",
               datetime: 1603311271,
               headline: "Boston Dynamics' dog-like robot can recharge on its own and gains popularity in Covid era",
               id: 5481385
               image: "https://image.cnbcfm.com/...",
               summary: 'One of the world's most ...
            },
            ...
          ]
}