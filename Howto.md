# How to get Instagram posts of your own profile

## Install Modified Contao-Aggregator
### Fresh Install
Download this repo and upload it's content to your contao installation in `system/modules/aggregator`. Install the Extension through the contao backend.

### Upgrade
Download this repo and upload the following files into `system/modules/aggregator` of your contao installation:
- `classes/AggregatorEngine.php`
- `dca/tl_settings.php`
- `languages/de/tl_settings.php`
- `languages/en/tl_settings.php`

## Get an access token

1. Go to instagram.com/developer and sign up as a developer. (If you haven't already)
2. Open the "Manage Clients"-section and register a new client. Enter your website address for the OAuth redirect_uri input field.
3. Under "Security" uncheck "Disable implicit OAuth".
4. go to `https://api.instagram.com/oauth/authorize/?client_id=CLIENT-ID&redirect_uri=REDIRECT-URI&response_type=token` where `CLIENT-ID` is the one of your previously created client and `REDIRECT-URI` is your website address as set up before.
5. Login and accept. You will be redirected to your website: `http://your-redirect-uri#access_token=ACCESS-TOKEN`. Copy the `ACCESS-TOKEN`
6. Go to `settings` in your contao backend. Enter your `ACCESS-TOKEN` in `Instagram Access Token`. Save.

## Add the aggregator
Add an aggregator source of the type `Instagram Profile`. Set any profile name, it doesn't matter as only the posts of your profile will be fetched.
Add the aggregator to an article.

# Restrictions
In sandbox mode, only the 20 most recent posts can be fetched. See [https://www.instagram.com/developer/sandbox/](https://www.instagram.com/developer/sandbox/)