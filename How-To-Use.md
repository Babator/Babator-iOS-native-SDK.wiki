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
[_babtorViewController setPlayer:self.mpPlayer.moviePlayer pageId:@"someid"];
_babtorViewController.delegate = self;
[_babtorViewController loadBabatorRecommendationsInto:self];

```

### Listen to Delegate Methods

```
- (void)replaceVideoAndPlay:(NSURL *)url {
    dispatch_async(dispatch_get_main_queue(), ^{
        [self.mpPlayer.moviePlayer stop];
        if (url) {
            NSLog(@"video-url: %@", url);
            [self.mpPlayer.moviePlayer setContentURL:url];
        }
        [self.mpPlayer.moviePlayer play];
    });
}

#pragma mark BabatorViewControllerDelegate
- (void)controller:(BabatorViewController *)controller didSelectVideo:(id<BBVideoParams>)videoParams {
    [self replaceVideoAndPlay:videoParams.url];
}
```

[See Basic Demo](https://github.com/Babator/ios-demo-app)
