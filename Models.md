### Author
`Author` class inherent from `django.contrib.auth.models.AbstractUser`.
```python
class Author(AbstractUser):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    bio = models.CharField(max_length=200, default="None", null=True, blank=True)
    host = models.CharField(default="", max_length=50)
    displayName = models.CharField(max_length=30, default="")
    github = models.URLField(default="", blank=True, null=True)
    url = models.URLField(default="", max_length=100)
```

### Friendship
We are using two tuples to maintain for one friendship. A Friendship object with `init_id = {Author A}` and `recv_id = {Author B}` means **"Author A is following Author B"**. When **"Author B is following Author A"** as well, the system will treat them as **friends**. 

`state` records the state of friend request. If it is 0, in previous case, Author B will get notified that Author A is following him/her. If it is 1, it means Author B have responded the requests, either have followed back or ignored. Therefore, Author B will not get notified anymore. If Author B follows back, a new `Friendship` object will be created with `init_id = Author B`, `recv_id = Author A`, and `state = 1`. So that they Author A won't get notified by this request.

```python
class Friendship(models.Model):
    init_id = models.ForeignKey(Author, on_delete=models.CASCADE, related_name='friends')
    recv_id = models.ForeignKey(Author, on_delete=models.CASCADE, related_name='follower')
    starting_date = models.DateTimeField(auto_now=True)
    # friendship request status
    # 0: pending
    # 1: init_id follows recv_id
    state = models.IntegerField(default=0)
```

### Node
This model is used for validation of remote nodes. 

`authUser` is an `Author` object we create for remote node **before** connecting. This is used for us to identify remote nodes. Remote nodes needs to send the hashed username and password to our server in order to access information. 

`remoteUsername` and `remotePassword` is what remote servers give us to in order to access their data. This authentication information will be send through a header in HTTP request, in the format: `Authorization: Basic hash(remoteUsername:remotePassword)`

```python
class Node(models.Model):
    # used for validation of remote nodes
    foreignHost = models.URLField(primary_key=True, default="")
    authUser = models.OneToOneField(Author, on_delete=models.CASCADE, related_name="node")
    sharePosts = models.BooleanField(default=True)
    shareImgs = models.BooleanField(default=True)
    # use for accessing endpoints on remote nodes
    remoteUsername = models.CharField(max_length=50)
    remotePassword = models.CharField(max_length=200)
```

### Post
`postauthor` is a foreign key of `Post` object. Therefore, if an author is deleted, his/her posts will be removed as well.
```python
class Post(models.Model):

    visible_type_choice = (
        ('PRIVATE', 'private to visibleTo list'),
        ('FRIENDS', 'private to my friends'),
        ('FOAF', 'private to friends of friends'),
        ('SERVERONLY', 'private to only firends on local server'),
        ('PUBLIC', 'public'),
    )

    postid = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    title = models.CharField(max_length=128)
    source = models.URLField(null=True)
    origin = models.URLField(null=True)
    description = models.CharField(max_length=200)
    postauthor = models.ForeignKey(Author, on_delete=models.CASCADE, related_name="postauthor")
    contentType = models.CharField(max_length=32, choices=content_type_choice, default='text/plain')
    content = models.TextField(blank=True)
    categories = models.CharField(max_length=250)
    published = models.DateTimeField(auto_now=True)
    visibility = models.CharField(max_length=10, choices=visible_type_choice, default='PUBLIC')
    visibleTo = models.TextField(blank=True)
    unlisted = models.BooleanField(default=False)
```

### Comment
`post` is the foreign key of `Comment` object. Therefore, if a post is deleted, its comments will be deleted as well.
```python
class Comment(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    commentauthor = models.ForeignKey(Author, on_delete=models.CASCADE, related_name='author')
    post = models.ForeignKey(Post, on_delete=models.CASCADE,related_name='post')
    comment = models.CharField(max_length=500)
    contentType = models.CharField(max_length=32, choices=content_type_choice, default='text/plain')
    published = models.DateTimeField(auto_now=True)
```