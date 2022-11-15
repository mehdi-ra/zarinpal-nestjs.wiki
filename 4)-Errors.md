We have a specific error class named `ZarinpalError` that will be thrown when something happens with `Zainpal` APIs therefore it can help you to differentiate between Zarinpal APIs errors and standard error classes like `Error` or `TypeError`.
For example pay attention to:
```
// Inside controller

  @Get('verify')
  async verify(@Query() query: ZarinpalVerifyQueryParams) {
    try {
      const transaction = await this.appService.findTransactionByAuthority(
        query.Authority,
      );

      this.zarinpalService.verifyTransaction({
        authority: query.Authority,
        amount: transaction.amount,
      });
    } catch (e) {
      if (e instanceof ZarinpalError) {
        throw new HttpException(e.message, e.statusCode);
      } else throw e; // Or detect what is the error
    }
  }
```

## ZarinpalError public interface...
| Name | Description |
| ---- | ----------- |
| code | Code of income error from `Zarinpal APIs`. More can be seen [here](https://docs.zarinpal.com/paymentGateway/error.html#%D8%A7%D8%B1%D8%B3%D8%A7%D9%84-%D8%A7%D8%B7%D9%84%D8%A7%D8%B9%D8%A7%D8%AA) |
| message | The error messages (in the Persian language). You can see a full list of errors [here](https://docs.zarinpal.com/paymentGateway/error.html#%D8%A7%D8%B1%D8%B3%D8%A7%D9%84-%D8%A7%D8%B7%D9%84%D8%A7%D8%B9%D8%A7%D8%AA) |
| statusCode | Conventional HTTP response status code related to type and message of income error |


