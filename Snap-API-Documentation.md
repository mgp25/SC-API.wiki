# Getting Started
## Account registration

Not updated yet

## Logging in

```php
$username = ""; // Your snapchat username
$password = ""; // Your snapchat password
$debug = false; // Set this to true if you want to see all outgoing requests and responses from server

$snapchat = new Snapchat($username, $auth_token, $debug);

//Login to Snapchat with your username and password
$snapchat->login($username, $password);
```

If you want to use an existing session, for example your mobile device session (so you don't need to login again), you need to set `$auth_token`, you can capture that token from your device using any proxy.

## Sending Snaps

```php
$imagePath = ""; // URL or local path to a media file (image or video)
$sendTo = array(); // Single or multiple recipients

// Send snap adding text to your image and 10 seconds
$snapchat->send($imagePath, $sendTo, "this is a test :D", 10);
```

## Setting a story

Remember that videos **must** be less or equal 10 seconds duration.

```php
$imagePath = ""; // URL or local path to a media file (image or video)
$snapchat->setStory($imagePath);
```

You can also set a text to the image story.

```php
$snapchat->setStory($imagePath, $time, $text);
```

## Getting your friend list

```php
$friends = $snapchat->getFriends();
```

## Getting Snaps

```php
// Get snaps data
$snapchat->getSnaps();

// Automatically downloads Snaps and store it in 'snaps' folder
$snapchat->getSnaps(true);
```

## Getting Friends Stories

```php
// Get stories data
$snapchat->getFriendStories();

// Automatically downloads Snaps and store it in 'stories' folder
$snapchat->getFriendStories(true);
```

## Adding / Deleting a friend

```php
$snapchat->addFriend($username);
```

```php
$snapchat->deleteFriend($username);
```