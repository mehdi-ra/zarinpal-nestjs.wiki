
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

      // Optional options:
      currency: 'IRR', // (IRR = ریال, IRT=تومان) default is IRR
      sandboxMode: false // default is false
    }),
  ],
})
export class AppModule {}

```