Please read this if you have a question, it might have been answered before.

## Index
1. [Snaps aren't downloading in 'snaps' folder](https://github.com/mgp25/Snap-API/wiki/Frequently-asked-questions#snaps-arent-downloading-in-snaps-folder)
2. [BadAuthentication](https://github.com/mgp25/Snap-API/wiki/Frequently-asked-questions#badauthentication)

## Snaps aren't downloading in 'snaps' folder

Set permissions to 'snaps' folder. See issue [#31](https://github.com/mgp25/Snap-API/issues/31)

## BadAuthentication

If you're receiving a `BadAuthentication` error when getting the authentication from Google's servers, follow these steps:

**1)** When signed in to your Google account, visit this page and click "Unlock": https://accounts.google.com/b/0/DisplayUnlockCaptcha

**2)** Enable 2-step verification

**3)** Generate a new App Password for "other" at this page: https://security.google.com/settings/security/apppasswords

**4)** Use that password for the Gmail password when setting up Snap-API.

If you are still facing this error, maybe your account or server its blocked, try with another account/server.