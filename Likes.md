So if post = Post.first
And user = User.first

issue.like(user)
issue.likes.count #=> 1
issue.unlike(user)
issue.likes.count #=> 0