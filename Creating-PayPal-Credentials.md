Before the PayPal Restful payment-module can be used, you need to create credentials so that PayPal "knows who you are".  Just follow these _relatively_ simple steps. You must have a PayPal _**business**_ account to continue!

1. [Log into your PayPal business account](https://www.paypal.com/mep/merchantapps/businesstools). You _should _see a link on the left side of the screen labelled "Business Tools"; click that. If you don't see that link, contact your PayPal representative.

![image](https://github.com/user-attachments/assets/54c11c67-8fae-42eb-9660-5a161d56524c)

2. From the next screen, find (you might need to scroll down) and click the "Online Checkout" button and then the "Get Started" button on the next page displayed.

![image](https://github.com/user-attachments/assets/34bf6784-0be7-4152-be16-328e06e04d5c)

3. You might be asked to provide a phone number and email address that customers can use to contact you.  Once you've supplied those, you'll see a screen similar to the following.  Click on the "Get Started" button in the block titled "Have a custom-built site?".

![image](https://github.com/user-attachments/assets/afce1fe7-1ec7-4e02-8ab0-514571edd1ca)

4. You'll see a screen similar to the following.  Click the "Expanded Checkout" button.

![image](https://github.com/user-attachments/assets/1e664144-4f29-4338-a27d-9b7c0918b26d)

5. You'll see a couple of 'transitional' screens. Click "Next" on the first and "Agree and Submit" on the next:

| | |
| ---- | ---- |
| ![image](https://github.com/user-attachments/assets/baa72cc7-4f06-46a3-94c2-114b3486787b) | ![image](https://github.com/user-attachments/assets/2696f9e4-6aae-4e76-b630-c4345741e284) |

6. Your PayPal account is now created, click on "Set Up Checkout" and then "Manage API Credentials":

| | |
| ---- | ---- |
| ![image](https://github.com/user-attachments/assets/7afe4976-f1c3-492a-bc6c-2d39d3675af6) | ![image](https://github.com/user-attachments/assets/8161e0a3-cc72-4a3b-ab23-78f60d1853a0) |

**Note**: In some cases, clicking "Setup Checkout" has been seen to loop you back to the screen shown in step 3.  If this is happening to you, open another tab and login to https://developer.paypal.com.  At that point, you should be able to create API credentials.

7. You'll see a screen similar to the following with the credentials you'll need to enable the PayPal RESTful payment module.  Make sure that you have toggled that switch to view your _**Live**_ credentials!  The **API Key** displayed is entered as the payment-module's _**Client ID**_ and the **Secret** is entered as the _**Client Secret**_ for the PayPal environment you've selected.

_**Note**_: You don't need to have Sandbox credentials unless you or your site's developer requires the PayPal sandbox for testing!

![image](https://github.com/lat9/paypalr/assets/2685585/64977847-5bf4-4141-a1b3-db7f38a91f1b)



