<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Using Babator SDK
=====

###To Import Babator & BabatorUI to main project

```
#import <BabatorUI/BabatorUI.h>
```

### Add property declaration

```
@property (nonatomic, strong) BabatorViewController *babtorViewController;
```
###Create BabatorViewController instance:
```
_babtorViewController = [[BabatorViewController alloc] initWithAPIKey:@"YOUR_API_KEY"];
_babtorViewController.suggestionsSize = 10;
[_babtorViewController addPlayer:self.mpPlayer.moviePlayer];
[_babtorViewController playerParentView:self.mpPlayer.moviePlayer.view];
 _babtorViewController.delegate = self;
[_babtorViewController loadBabatorRecommendationsInto:self];
```

### Listen to Delegate Methods

```
#pragma mark BabatorViewControllerDelegate
- (void)controller:(BabatorViewController *)controller didSelectVideo:(id<BBVideoParams>)videoParams {
    [self.mpPlayer.moviePlayer stop];
    [self.mpPlayer.moviePlayer setContentURL:videoParams.url];
    [self.mpPlayer.moviePlayer play];
}


[See Basic Demo](https://github.com/Babator/ios-demo-app)