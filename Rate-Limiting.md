Starting with version 2.1.0, IEXSharp will automatically rate limit if you send requests too quickly.
This is done with an exponential back-off strategy when a [429 HTTP code](https://iexcloud.io/docs/api/#error-codes) is returned by IEX. 
This is the reason that [Polly](http://www.thepollyproject.org/) is now a dependency.