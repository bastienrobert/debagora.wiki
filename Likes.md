So if post = Post.first <br>
And user = User.first <br>
<br>
issue.like(user)<br>
issue.likes.count #=> 1<br>
issue.unlike(user)<br>
issue.likes.count #=> 0<br>