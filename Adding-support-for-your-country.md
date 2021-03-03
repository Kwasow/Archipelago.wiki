Every country has different rules on taxing your savings and we want to reflect that in the app. Since I don't know the rules in every country in the world I ask for your help in spreading the app to new markets.

Please follow this process to add your country. I tried to make it easy, so even if you don't know programming, you can still contribute.

### 1. Check if your country isn't already added

It will take some time between adding your country and releasing an update to the Play Store. Under the "Code" tab navigate to `app/source/main/assets/countries/` and look for your country. If it's not present, then proceed.

### 2. Open an issue

In the "Issues" tab open a new issue (use the template - then your additions will be processed faster). You may include the necessary details in the issue itself or as a comment in the discussion. If you choose the latter it will be assumed, that you are willing to provide the details yourself.

The app provides a way to track 4 different ways of saving. Most countries have tax policies for your savings (it is usually what you earn from them that is taxed) and the app should know that to provide a good user experience.

You can create the details in two forms:
<details>

<summary>Plain text (easy)</summary>

***

This is an example for providing the details:
* Savings accounts - taxed:
    + Rate: Flat, 19%
    + Taxation: automatic _(meaning subtracted automatically)_
* Investment accounts
    + Rate: Flat, 19%
    + Taxation: automatic
* Stocks
    + Rate: Flat, 19%
    + Taxation: manual _(meaning the user has to take care of it on their own)_
* Cryptocurrencies
    + Rate: Flat, 19%
    + Taxation: manual _(meaning the user has to take care of it on their own)_

Or with progressive taxes:
* Savings accounts - taxed:
    + Rate: Progressive
    + What is taxed: income _(meaning the interests)_
    + Brackets:
        - 0 - 1000: 0%
        - 1000 - 5000: 10%
        - 5000+ : 15%
    + Taxation: automatic
* Investment accounts
    + Rate: Progressive
    + What is taxed: savings _(meaning the amount you hold)_
        - 0 - 1000: 0%
        - 1000 - 5000: 10%
        - 5000+ : 15%
    + Taxation: automatic
* Stocks
    + Rate: Flat, 19%
    + Taxation: manual _(meaning the user has to take care of it on their own)_
* Cryptocurrencies
    + Rate: Flat, 19%
    + Taxation: manual _(meaning the user has to take care of it on their own)_

Apart from these please provide the currency symbol, ex. "USD", "EUR", "PLN".

</details>

<details>

<summary>As JSON</summary>

***
An example json is:
```json
{
  "full name": "Poland",
  "country code": "PL",
  "currency symbol": "zł",
  "taxes": {
    "savings": {
      "taxed": "income",
      "automatic": true,
      "brackets": [
        [
          0,
          -1,
          19
        ]
      ]
    },
    "investment": {
      "taxed": "income",
      "automatic": true,
      "brackets": [
        [
          0,
          -1,
          19
        ]
      ]
    },
    "stock": {
      "taxed": "income",
      "automatic": false,
      "brackets": [
        [
          0,
          -1,
          19
        ]
      ]
    },
    "crypto": {
      "taxed": "income",
      "automatic": false,
      "brackets": [
        [
          0,
          -1,
          19
        ]
      ]
    }
  }
}
```
Fields:

`full name` the name of your country in English

`country code` the 2-letter country code

`currency symbol` is the most commonly used symbol of the currency (ex. "$")

`taxes` an object containing tax details

`savings` a savings account (usually with access to the money all the time, with monthly interests) - often taxed the same way as investments

`investments` an investment

`stock` from a stock exchange

`crypto` earnings from cryptocurrencies

Each of these last 3 objects hold:

`taxed` information whether it's your income or savings that are taxed (can be `"income"` or `"savings"`)

`automatic` whether the tax is subtracted automatically or not (`true|false`)

`brackets` an array of arrays, containing the different tax policies for different amounts. Each of the array should contain 3 integer values:
1. The starting value of the bracket (inclusive)
2. The ending value of the bracket (exclusive) - -1 will be treated as unlimited
3. The tax amount (in percents)

If the rate is flat, then there is only one bracket, from 0 to -1 (infinity)

</details>

### 3. Provide the necessary data (pull request optional)

If you created a JSON file in step two and know how to create pull requests, then please fork the main repo, add the file under `app/source/main/assets/countries/` with the name being the {2-letter country code}.json and open a pull request. Remember to mention the issue number in your pull request - it will be easier to manage.

### 4. Credits

If you wish to be credited in the app by your GitHub username or real name, please state so in the issue.