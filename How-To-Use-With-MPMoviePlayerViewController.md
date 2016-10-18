<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Using Babator SDK
=====

###Note: The MPMoviePlayerViewController class is formally deprecated in iOS 9 
###To Import Babator & BabatorUI to main project

```
#import <BabatorUI/BabatorUI.h>
```

###interface

```
@interface ViewController () <BabatorViewControllerDelegate>
```

### Add property declaration

```
@property (nonatomic, strong) BabatorViewController *babtorViewController;
```
###Create BabatorViewController instance (For MPMoviePlayerViewController):
```
_mpPlayer = [[MPMoviePlayerViewController alloc] initWithContentURL:[NSURL URLWithString:@"http://download.itcuties.com/teaser/itcuties-teaser-480.mp4?source=babator"]];
_mpPlayer.moviePlayer.shouldAutoplay = YES;
[_mpPlayer.moviePlayer setControlStyle:MPMovieControlStyleFullscreen];

[self presentMoviePlayerViewControllerAnimated:_mpPlayer];

CGSize screen = self.view.frame.size;
_playerRect = CGRectMake(0, 0, screen.width, screen.height);
[self.view addSubview:_mpPlayer.view];
_babtorViewController = [[BabatorViewController alloc] initWithAPIKey:@"YOUR_API_KEY"];
_babtorViewController.suggestionsSize = 10;

//If player is passed to the framework, you need to remove the observer.
//If view controller is passed, the framework will remove the observer.
[[NSNotificationCenter defaultCenter] removeObserver:self.mpPlayer
                                                    name:MPMoviePlayerPlaybackDidFinishNotification
                                                  object:nil];
//For better results, pageId should be unique per View (For example, it can be the article title)
 [_babtorViewController setPlayer:self.mpPlayer pageId:@"UIVIEW_NAME_OR_CATEGORY_NAME"];
_babtorViewController.delegate = self;
```
###viewWillDisappear:
```
- (void)viewWillDisappear:(BOOL)animated {
    [super viewWillDisappear:animated];
    if (_mpPlayer.moviePlayer.fullscreen) {
        return;
    }

    [_babtorViewController removeBabatorRecommendations];
    _babtorViewController = nil;
    [_mpPlayer.moviePlayer stop];
    [_mpPlayer removeFromParentViewController];
}
```

###Handle screen rotation:
```
- (void)viewWillTransitionToSize:(CGSize)size withTransitionCoordinator:(id<UIViewControllerTransitionCoordinator>)coordinator {
    [coordinator animateAlongsideTransition:^(id<UIViewControllerTransitionCoordinatorContext>  _Nonnull context) {
        if (size.width < size.height) {
            _mpPlayer.view.frame = _playerRect;
        } else {
            _mpPlayer.view.frame = (CGRect){CGPointZero, size};
        }
    } completion:nil];
}
```

### Listen to Delegate Methods

```

- (void)controller:(BabatorViewController *)controller didSelectVideo:(id<BBVideoParams>)videoParams {
    [self replaceVideoAndPlay:videoParams.url];
}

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

- (void)didSelectDone:(BabatorViewController *)contoller {
    [self.mpPlayer dismissViewControllerAnimated:YES completion:^{
        [self.navigationController popViewControllerAnimated:YES];
    }];
}

```

[See Basic Demo](https://github.com/Babator/ios-demo-app)
