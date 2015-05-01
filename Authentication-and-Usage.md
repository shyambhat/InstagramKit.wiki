#### Configuration

Head over to ```http://instagram.com/developer/clients/manage/``` to register your app with Instagram and set the right credentials for ```InstagramKitAppClientId``` and ```InstagramKitAppRedirectURL``` in InstagramKit.plist. 

```InstagramKitAppClientId``` is the Client ID you received from the Instagram Developer Dashboard.

```InstagramKitAppRedirectURL``` can be any URL of your choice. 
You can use http://localhost as well if you don't need to access a backend of any sort. 

Alternatively, you can have the same keys configured in your app-wide Info.plist settings file.


#### Authentication

In order to make Authenticated calls to the API, you need an Access Token and often times a User ID. To get your Access Token, the user needs to authenticate your app to access his Instagram account. 

To do so, redirect the user to 
```https://instagram.com/oauth/authorize/?client_id=[Client ID]&redirect_uri=[Redirect URI]&response_type=token``` 


#### Scope
All apps have basic read access by default, but if you plan on asking for extended access such as liking, commenting, or managing friendships, you need to specify these scopes in your authorization request using the IKLoginScope enum. 

_Note that in order to use these extended permissions, first you need to submit your app for review to Instagram._

_For your app to POST or DELETE likes, comments or follows, you must apply to Instagram here : https://www.facebook.com/help/instagram/contact/185819881608116#_

```Objective-C
    IKLoginScope scope = IKLoginScopeRelationships | IKLoginScopeComments | IKLoginScopeLikes;
    NSDictionary *configuration = [InstagramEngine sharedEngineConfiguration];
    NSString *scopeString = [InstagramEngine stringForScope:scope];
    NSURL *url = [NSURL URLWithString:[NSString stringWithFormat:@"%@?client_id=%@&redirect_uri=%@&response_type=token&scope=%@", configuration[kInstagramKitAuthorizationUrlConfigurationKey], configuration[kInstagramKitAppClientIdConfigurationKey], configuration[kInstagramKitAppRedirectUrlConfigurationKey], scopeString]];

    [mWebView loadRequest:[NSURLRequest requestWithURL:url]];
```

Once the user grants your app permission, they will be redirected to a url in the form of something like ```http://localhost/#access_token=[access_token]``` and ```[access_token]``` will be split by a period like ```[userID].[rest of access token]```. 
Once you have the Access Token and User ID saved, you can create a Instagram Engine object and start using the various methods available. 


#### Usage

Below is an example of how to retrieve the media from a user's feed:

```Objective-C
//This is the object used to get data from the user's feed

InstagramEngine *engine = [InstagramEngine sharedEngine];
engine.accessToken = token; //Token received from redirect url

[engine getMediaForUser:userID count:20 maxId:nil  withSuccess:^(NSArray *media, InstagramPaginationInfo *paginationInfo) {
 	//media is now array of InstagramMedia objects that can be used       

    } failure:^(NSError *error) {
      //Handle error here

    }];
```