
### installation
Installation is very simple and can be done using below commands:

```
yarn add zarinpal-nestjs // Or
npm install --save zarinpal-nestjs // Or
```

### Register the module
After successful installation you need to register zarinpal-nestjs module in your NestJs application:

```
@Module({
  imports: [
    ZarinpalModule.register({
      // Required options:
      callBackUrl: 'https://google.com',
      merchantId: '32 character long merchant_id',
    }),
  ],
})
export class AppModule {}

```
### Module Avalaible options:
| name | Description | default|
|---   |---          | ---    |
|callBackUrl (required)| The URL that Zarinpal redirects the user to after payment is made. | No Default - Required |
|merchantId (required)| MerchantId you received from Zarinpal registration. | No Default - Required |
| currency (optional) | The currency of transaction amount. (IRR), (IRT) | IRR|
| sandbox (optional)  | Every URL replaced with a sandbox form. [read more here](https://docs.zarinpal.com/paymentGateway/sandbox.html) | false|