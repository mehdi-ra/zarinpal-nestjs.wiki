You need to open an unpaid transaction on `Zarinpal` services, for that you should use `openTransaction` method implemented on `ZarinpalService` that is injected inside a `Service` or a `Controller`.


### Inject inside the class
You can check one simple example of injecting the `service`:

```
import { ZarinpalService } from 'zarinpal-nestjs';
@Controller('transaction')
export class AppController {
  constructor(
    private readonly zarinpalService: ZarinpalService,
  ) {}

```


## Open transaction
You should use `openTransaction` method to create a transaction on zarinpal API's. 
```
  async openTransaction(): Promise<ZarinpalRequestResult['data']> {
      const transactionResult = await this.zarinpalService.openTransaction({
        amount: 1000,
        description: 'Buying a car (example)',
      });

     return transactionResult;
  }
```


### Open transaction options
Starred options are `required`.
| Name     | Description    | Default    |
| -------- | -------------- | ---------- |
| amount*  | The price      | No default - required |
| description*  | Description for transaction      | No default - required |
| callback_url  | Callback URL That will be replaced if you pass   | Module registered option `callbackUrl` |
| merchant_id   | Id of merchant      | Module registered option `merchantId` |
| currency   | Currency of transaction      | Module registered option (default is IRR) |
| metadata   | The information of a user (`Phone`, `Email`)     | No default |


## Generate Start Pay URL
As you know you need to redirect the user to the payment gate, then the user can pay the bill. After you open a transaction and get the authorization code, you can generate the URL using `transactionOpen` result like:
```
  async openTransaction(): Promise<string> {
      const transactionResult = await this.zarinpalService.openTransaction({
        amount: 1000,
        description: 'Buying a car (example)',
      });
      
      // Something like https://www.zarinpal.com/pg/StartPay/A00000000000000000000000000387664294
      return this.zarinpalService.generateUrl(transactionResult);
  }
```

