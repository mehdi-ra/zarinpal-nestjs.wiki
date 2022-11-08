When the completes the payment process, you need to verify you get the result and verify the transaction, If not the price will be returned to the user after an amount of time. After the payment process is completed by the user, the Zarinpal service will redirect the user to the `callbackUrl` you pass into `ZarinpalModule.register(options)`. It's better to define the endpoint using predefined validators as you can see next:

### Get Verify parameters using specific validator
```
@Get()
async verifyTransaction(@Query() query: ZarinpalVerifyQueryParams) {
  // Do stuff with query params.
}
```

## Verify using `ZarinpalService`

In above example, I used `ZarinpalVerifyQueryParams` as type of query parameter. If you enabled [Validation](https://docs.nestjs.com/techniques/validation) on your `NestJs` app this filter will validate income query parameters for you. Okay, now it's time to validate our transaction that the user has completed its process:

```
@Get()
async verifyTransaction(@Query() query: ZarinpalVerifyQueryParams) {
    const transaction = await this.appService.findTransactionByAuthority(
      query.Authority,
    );

    await this.zarinpalService.verifyTransaction({
      authority: query.Authority,
      amount: transaction.amount,
    });
}
```
### Verify the transaction options interface.
| Name  | Description |
| ----- | ----------- |
| authority* | The transaction unique id, accessible from `query params`. |
| amount*    | Amount of transaction ( You need to store the transaction result when you are opening theme and search them in this phase) |
| merchant_id (optional) | Merchant unique ID, better to leave it undefined |
 