(culled from [https://medium.com/@badruayomaya/laravel-paystack-curl-error-e21ffbe9b384](https://medium.com/@badruayomaya/laravel-paystack-curl-error-e21ffbe9b384))

## Why this error 🤕?

Transfer of sensitive information is typically done under the cover of digital certificates. The certificate will help confirm to the recipient that the sender is actually who they claim they are. Digital certificates are issued by certificate authorities.

A list of trusted certificate authorities and their root certificates are installed on a server when a digital certificate is applied to the server. Transactions over regular HTTPS will revert to this list for communication. However, CURL does not follow the rules. You need to tell curl about the ca root certificates.

## How to resolve 👍 ?

To resolve the error, you need to define your CURL certificate authority information path

To do that, 

1. Download the latest curl recognized certificates here: https://curl.haxx.se/ca/cacert.pem
2. Save the cacert.pem file in a reachable destination. 
3. Then, in your php.ini file, scroll down to where you find [curl]. 
4. You should see the CURLOPT_CAINFO option commented out. Uncomment and point it to the cacert.pem file. You should have a line like this:

```txt
curl.cainfo = “certificate path\cacert.pem”
```

Save and close your php.ini. Restart your webserver and try your request again.

If you do not set the right location, you will get a CURL 77 error.

Special thanks to [@badruayomaya](https://github.com/badruayomaya) for writing this piece. Originally he faced the [issue](https://github.com/unicodeveloper/laravel-paystack/issues/14#issuecomment-281462966) while using the [Laravel-Paystack](https://github.com/unicodeveloper/laravel-paystack) plugin.