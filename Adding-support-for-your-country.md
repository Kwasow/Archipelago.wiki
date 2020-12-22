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
* Cash - not taxed
* Savings accounts - taxed:
    + Rate: Flat, 19%
    + Taxation: automatic _(meaning subtracted automatically)_
* Investment accounts
    + Rate: Flat, 19%
    + Taxation: automatic
* Stocks
    + Rate: Flat, 19%
    + Taxation: manual _(meaning the user has to take care of it on their own)_

Or with progressive taxes:
* Cash - not taxed
* Savings accounts - taxed:
    + Rate: Progressive
    + What is taxed: income _(meaning the interests)_
    + Brackets:
        - 0 - 999.99: 0%
        - 1000 - 4999.99: 10%
        - 5000+ : 15%
    + Taxation: automatic
* Investment accounts
    + Rate: Progressive
    + What is taxed: savings _(meaning the amount you hold)_
        - 0 - 999.99: 0%
        - 1000 - 4999.99: 10%
        - 5000+ : 15%
    + Taxation: automatic
* Stocks
    + Rate: Flat, 19%
    + Taxation: manual _(meaning the user has to take care of it on their own)_

</details>

<details>

<summary>As JSON</summary>

***

```

```

</details>

### 3. Provide the necessary data (pull request optional)

If you created a JSON file in step two and know how to create pull requests, then please fork the main repo, add the file under `app/source/main/assets/countries/` with the name being the {2-letter country code}.json and open a pull request. Remember to mention the issue number in your pull request - it will be easier to manage.

### 4. Credits

If you wish to be credited in the app by your GitHub username or real name, please state so in the issue.