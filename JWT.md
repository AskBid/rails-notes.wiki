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

***

### Examples

post request with the creation of a user
```js
fetch(`${BACKEND_URL}/users`,{
  method:'POST',
  headers: {
    "Content-Type":"application/json",
    "Accept": "application/json"
  },
  body: JSON.stringify(this)
})
```

once in the backend controller we encode a token to hold some data. 
```ruby
def create
    user = User.create(params.permit(:username, :password))
    @token = encode_token(user_id: user.id) if user       
    render json: { user: user, token: @token, errors: user.errors.messages }, status: :created
end
```

that token will be saved somewhere in the frontend, perhaps in `localStorage`. We can then send it in the headers back to the backend.
```js
fetch("http://localhost:3000/users/2",{
    method:'GET',
    headers: {
      "Authorization": "eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxfQ.7NrXg388OF4nBKLWgg2tdQHsr3HaIeZoXYPisTTk-48",
      "Content-Type":"application/json",
      "Accept": "application/json"
    },
})
```


in the backend we can use methods from `app/controllers/application_controller.rb` to decode the token and verify that has the rights to request the data.
```ruby
   def decoded_token
      if auth_header()
         token = auth_header.split(' ')[1]
         begin
            JWT.decode(token, "#{ENV['SECRET']}", true, algorithm: 'HS256')
         rescue JWT::DecodeError
            nil
         end
      end
   end

   def auth_header
      request.headers['Authorization']
   end

   def encode_token(payload)
      JWT.encode(payload, "#{ENV['SECRET']}")
   end
```
notice that once you send a request inside any controller method, you can access the hash `request` where you can find all the headers.