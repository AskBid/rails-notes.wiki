To enable Strong Params open up `config/application.rb` and delete the line that says:
```ruby
config.action_controller.permit_all_parameters = true
```

```ruby
# app/controllers/posts_controller.rb

def create
  @post = Post.new(params.require(:post).permit(:title, :description))
  @post.save
  redirect_to post_path(@post)
end

def update
  @post = Post.find(params[:id])
  @post.update(params.require(:post).permit(:title))
  redirect_to post_path(@post)
end
```

The code above tell us that `params` must contain a key `:post`. If it's not included then it fails and the user gets an error. 
`#permit` is a bit looser, the params hash may have whatever keys are in it. 
So in the create case, it may have `:title` and `:description`.

Drying:

```ruby
def create
  @post = Post.new(post_params(:title, :description))
  @post.save
  redirect_to post_path(@post)
end

def update
  @post = Post.find(params[:id])
  @post.update(post_params(:title))
  redirect_to post_path(@post)
end

private


# We pass the permitted fields in as *args;
# this keeps `post_params` pretty dry while
# still allowing slightly different behavior
# depending on the controller action. This
# should come after the other methods

def post_params(*args)
  params.require(:post).permit(*args)
end
```