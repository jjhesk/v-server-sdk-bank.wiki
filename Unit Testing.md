##Login platform UAT test run down list

1. login as a developer  
  1.1 go to the developer profile to check the vcoin served number (1)  
2. App registration  
  2.1 register a new app on ios for approval and look for errors  
  2.2 register a new app on ios for disapproval and look for errors  
  2.3 register a new app on android for approval and look for errors  
  2.4 register a new app on android for disapproval and look for errors  
3. see the pending status and look for errors  
  3.1 go to the developer profile to check the vcoin served number (2)   
  3.2 look for the balancing of the deducted vcoin amount.  
4. login as an administrator and go to APP REG tab  
5. Application processing  
  5.1 approve a new pending app in both iOS and android and look for errors  
  5.2 disapprove a new pending app in both iOS and android  and look for errors  
6. check on the top tabs to see the listings for beta and launched apps  
  6.1 see the Beta list and check the recently approved apps and see their coin history  
  6.2 see the beta list and check the recently approved apps and make 1 to 2 coin transactions by the button "operate beta coin balance", button "R" for retrieve the balance of that app coin.  Please also mark down the related errors messages if any.  

### Please assign staffs to make tests of the platform  
7. edit the existing data on beta  
  7.1 using the admin role to find an app with launched status  
  7.2 edit the data including adding a picture with url and edit title field and the description field with single quotion ' and double quotions ". Then update the app data.  
  7.3 look for slow performance and data errors.  

## API rundown  
1. Making e-coupon item on cms server and making settings as following:  
  * set [Game Play] = FIFO Web Redemption  
  * set [Total Stock Available] as a number. For example: 2  
  * set V Coin VAL as a number. For example: 3  
  * set coupon type = unique  
  * set vendor selection, title, T and C, Coupon details, offer expiry date, redeem days = 4, and also enter proper information on the rest of the fields as desired.
  * Publish this post
2. go back to the same post and using Add Coupon Metabox and adding 10 coupon codes
  * Please generate the codes from [Code Gen](http://www.randomcodegenerator.com/generate-codes#result)
  * Update the post
3. Using the VcoinApp and login as a user with more than 300 coins.  
4. Find the post for that e-coupon as mentioned above.  
5. Make a redemption transaction.  
6. Login on the web portal with this user identity.  
7. Go to Coin History.  
  7.1 Check for the recent transaction. If the this e-coupon cost 3 coins and there should a transaction history for 3 coins. Check the history time and memo of the transaction.  
8. Go to Tab Online Reg  
8.1 Find and check the most recent transactions  
8.2 Register with personal data.  
8.3 See the responses.  
