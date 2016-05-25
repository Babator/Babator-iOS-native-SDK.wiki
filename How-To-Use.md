<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Using Babator SDK
=====

###To Import Babator & BabatorUI to main project

```
#import <Babator-iOS-SDK/Babator.h>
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
CGFloat listY = self.mpPlayer.view.frame.size.height + self.mpPlayer.view.frame.origin.y;
CGFloat listHeight = screen.height - listY;
[self.view addSubview:_babtorViewController.view];
_babtorViewController.view.frame = (CGRect){0, listY, screen.width, listHeight};

```

### Listen to Delegate Methods

```
#pragma mark BabatorViewControllerDelegate
- (void)controller:(BabatorViewController *)controller didSelectVideo:(id<BBVideoParams>)videoParams {
    [self.mpPlayer.moviePlayer stop];
    [self.mpPlayer.moviePlayer setContentURL:videoParams.url];
    [self.mpPlayer.moviePlayer play];
}
```

### Video Rotation

```


- (void)viewWillTransitionToSize:(CGSize)size withTransitionCoordinator:(id<UIViewControllerTransitionCoordinator>)coordinator {
    [coordinator animateAlongsideTransition:^(id<UIViewControllerTransitionCoordinatorContext>  _Nonnull context) {
        if (size.width < size.height) {
            _mpPlayer.view.frame = _playerRect;
            _babtorViewController.view.hidden = NO;
        } else {
            _babtorViewController.view.hidden = YES;
            _mpPlayer.view.frame = (CGRect){CGPointZero, size};
        }
    } completion:nil];
}


```

[See Basic Demo](https://github.com/Babator/ios-demo-app)