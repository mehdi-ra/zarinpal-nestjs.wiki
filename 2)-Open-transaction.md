# Opening transaction
You need to open an unpaid transaction on `Zarinpal` services, for that you should use `openTransaction` method implemented on `ZarinpalService` that is injected inside a `Service` or a `Controller`.


### Inject inside class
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
```
  async openTransaction(): Promise<string> {s
      const transactionResult = await this.zarinpalService.openTransaction({
        amount: 1000,
        description: 'Buying a car (example)',
      });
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
| metadata   | The information of user (`Phone`, `Email`)     | No default |