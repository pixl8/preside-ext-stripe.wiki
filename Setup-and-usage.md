# Configuring the extension

## Security credentials

Once the extension has been installed and activated, you can set your Stripe credentials by going to `System -> Settings -> Stripe credentials`.

## Rendering a custom Stripe Payment button

A custom Stripe Payment button is a button that, when clicked, will pop-up a Stripe card entry form. The user fills in the form and submits card details to Stripe. Once complete, Stripe will give your application a token with which to charge the card instantly or setup subscriptions (more on that later). You can see Stripe's documentation on it here: https://stripe.com/docs/checkout#integration-custom.

In your application, you can use the `renderStripePaymentButton()` helper function to render a payment button. This must be contained within an HTML form whose submit action will ultimately process the charge / subscription. For example:

```
<form action="#event.buildLink( linkTo='myStripeProcessingAction' )#" method="POST">
    #renderStripePaymentButton(
          buttonName  = "myButton"
        , buttonClass = "btn btn-success"
        , buttonLabel = "Pay, now!"
        , name        = "My awesome product"
        , description = "Pay for this really cool stuff by filling in your card details below"
        , amount      = 5000
        , currency    = "GBP"
    )#
</form>
```