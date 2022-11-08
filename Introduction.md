# Zarinpal Adaptor for `NestJs`.

<p align="center">
  <a href="http://nestjs.com/" target="blank"><img src="https://nestjs.com/img/logo-small.svg" width="200" alt="Nest Logo" /></a>
</p>

[circleci-image]: https://img.shields.io/circleci/build/github/nestjs/nest/master?token=abc123def456
[circleci-url]: https://circleci.com/gh/nestjs/nest

Use zarinpal payment features as easy as drinking water on Nestjs framework.
This version is usable on your services without any problem.


# Features:
- Easy to use.
- Light and fast.
- Any dependency to other zarinpal packages.
- Specific error type (ZarinpalError).

## How to use:
The process is very simple and includes:

- Open transaction on Zarinpal.
- Generate url using result and redirect user to startPay page.
- User will be redirected after payment is done to verify url you specified.
