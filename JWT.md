[youtube video](https://www.youtube.com/watch?v=HxvLVF2n4LY)

`gem 'jwt'`

`rails c`

```
JWT
=>JWT
```

`data = {example: 'data'}`

`Rails.application.secrets.secret_key_base`
gives always the same, not sure if for each app or machine or time?

you would usually use the secret produced by this command but for this example we will use 'blah':
`secret = 'blah'`

```
`JWT.encode data, secret, 'HS256'`
 => "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJleGFtcGxlIjoiZGF0YSJ9.jf4K2K7MLOHkSwsBbL0mvQsDRJZWLVakvhfWTclF2-c" 
```
'HS256' is a type of algorithm encoding.
If you go on https://jwt.io/ debugger and copy the token above, it will tell you the data that is encoded in it because the data isn't hidden, it is verified by the signature, so on the same page we can also verify if the signature is correct.

So we use this token to transfer `:username` and `:password` we don't need to store the token on database.

You can set different characteristics on the token as expiry time and so on.

![](https://miro.medium.com/max/1060/1*pilZE1uym98TSGhQg2BzLQ.png) 

[Medium article](https://medium.com/swlh/auth-with-json-web-tokens-bcrypt-part-i-rails-3afd71751ea)