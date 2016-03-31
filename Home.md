# MoonMail v2 - Core

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/rGod4d/4173732782-cloudcraft%20-%20MoonMail%20v2%20-%20global.png?Signature=xmn8iE1PhxOjvT1XIlYSWmt6D7o%3D&Expires=1459438164&AWSAccessKeyId=AKIAIWY5XSVPZPDQYRQQ&versionId=null)
This is the main repo for the MoonMail core, which includes all the services, except users and billing management.

## Beta version requirements

*(The first two paragraphs relate to user and billing management, so they won't be included in the Core)*

*An user can sign up using either his own email, or Facebook's or Google's account, and he'll be automatically assigned to the Free Plan, which allows to send 5 campaigns a month to 250 recipients each. He can upgrade to the Paid Plan, which will assign that user's account a specific Amazon SES endpoint from the endpoints pool, and allow him to send unlimited campaigns to unlimited users (only restricted by his endpoint limit). He'll be prompted to add a credit card. If at some point he cancels or downgrade his subscription, his endpoint will go back to the pool. The “free” user is assigned a from email address which is sender@moonmail.io (this cannot be changed), though he can change the From name and the Reply_to email. A paying user can add as many sender email addresses as he likes. He'll receive the Amazon verification email and he cannot use that address until he verifies it.*

*Paying users will be billed monthly. They'll have a fixed fee ($9.99 USD) and a usage fee ($0.3 USD every 1000 emails sent). If the payment fails, his account will be blocked, he'll be prompted to add a new card, and he won't be able to use his account until the payment was processed.*

An user can **create mailing lists**, which are in fact a set or recipients. Each **recipient** will have a mandatory attribute, **email address**, and two optionals, **name** and **surname**. Email addresses within a list are unique, but can be included in different lists. **Recipients** will be **disabled** from the list if the person who received the email clicked on the **unsubscribe** link, the email was marked as **spam**, added to the Amazon **supression list** or it was **bounced**.

An user can **create mailing campaigns**. Each one of them will have a **name**, a **sender**, one or multiple **recipient lists**, a **subject**, a **body**, **unsubscribe text** and a **status** (draft, sending, sent). **Liquid tags** can be included, for now only email, name, surname and unsubscribe_link (the latter is mandatory in every campaign). **Images** can be included in the campaign, and will be uploaded to an **S3 bucket**, so that in the body we only insert a img element with a reference to that S3 object.

An user can **send mailing campaigns**. When he tries it, we check if that campaign can be sent by that user (this is, it doesn't exceed his SES endpoint sending limits) and send it with the specified sender. All the **links** included in the campaign body will be replaced for a link to our links service, which will keep a **count** of the times a certain campaign was **clicked** and forward the user to the correct URL. A pixel image will be also included in the body, to keep track of the **opens**.

### Use cases

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/rGod4d/2966667253-mm_use_case_user.png?Signature=HC8fhPFE4QBWXKQ%2F9wgw3MIld3I%3D&Expires=1459438169&AWSAccessKeyId=AKIAIWY5XSVPZPDQYRQQ&versionId=null)

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/rGod4d/4032850171-mm_use_case_admin.png?Signature=xD%2FGxIPkHESlPmIv9EArP68uYGg%3D&Expires=1459438169&AWSAccessKeyId=AKIAIWY5XSVPZPDQYRQQ&versionId=null)

## Architecture

MoonMail is entirely developed using Serverless. The project will have two components: `api` and `events`. The former holds the REST API used to communicate with the app, and that will be used by the frontend AngularJS app. `Events` contains the whole business logic of the application.

### Frontend

* [App](app): end user dashboard. All the user interactions with the services, are done using this Angular (S3) one page site.
* [Admin](Admin): admin dashboard. All the admin interactions with the services, are done using this Angular (S3) one page site.

### API component

TODO

### Events component

* [Lists & recipients](Lists & recipients): it's a service that handles the management of lists/recipients. Actions like list un/subscribe, bounce, spam report, update the recipient status within the DB. CSV/xls import of recipients hit also this API. All data is stored within a DynamoDB.
* [Campaigns](Campaigns): it's a service that handles the management of campaigns.
* [Sender](Sender): this service’s duties are, primarily, composing emails and sending them. It reads emails to be sent from SNS, it composes them (which involves parsing liquid tags) and sends them through SES.
* [Links](Links): all the links in an email are parsed so that they hit Links service first, which forward the user to the correct URL and register that click, by incrementing the clicks counter.
* [Editor](Editor): this is an Angular or React microservice which handles the edition/creation of email templates along with the template marketplace.