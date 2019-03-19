```go

q, err := url.ParseQuery(req.Body)
if err != nil {
	return Response{StatusCode: 400, Headers: headers}, errors.Wrap(err, "Bad input")
}

from := q.Get("From")
body := q.Get("Body")
to := q.Get("To")

```

[see this for full working example](https://github.com/mmmanyfold/warm-cookies-sms/blob/master/serverless/register/main.go)