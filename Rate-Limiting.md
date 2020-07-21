Starting with version `2.1.0`, IEXSharp will automatically rate limit if you send requests too quickly.
This is done with an exponential back-off strategy when a [429 HTTP code](https://iexcloud.io/docs/api/#error-codes) is returned by IEX. 
This is the reason that [Polly](http://www.thepollyproject.org/) is now a dependency.

Starting with version `2.2.0`, there are additional rate limiting options, which can be specified using [`RetryPolicy`](https://github.com/vslee/IEXSharp/blob/c867f9264fc4b6a928f9a4776756eabceb0a698d/IEXSharp/IEXCloudClient.cs#L48):
* `Manual`: No rate limiting, and pass errors through to the `IEXResponse.ErrorMessage` property
* `NoWait`: No rate limiting, but eat error messages and print to Debug console instead
* `Linear`: Linear backoff policy, which starts at 250ms and increases linearly with each successive "error 429" or "ServiceUnavailable". Eats error messages and prints to Debug console instead
* `Exponential`: Exponential backoff policy, which starts at 250ms and increases exponentially with each successive "error 429" or "ServiceUnavailable". Eats error messages and prints to Debug console instead