<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Using Babator SDK
=====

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
###Create BabatorViewController instance:
```
_mpPlayer = [[MPMoviePlayerViewController alloc] initWithContentURL:[NSURL URLWithString:@"http:\/\/mediadownload.calcalist.co.il\/Calcalist_TV\/2015\/sony_xperia_z5.mp4?source=babator"]];
_mpPlayer.moviePlayer.shouldAutoplay = YES;
[_mpPlayer.moviePlayer setControlStyle:MPMovieControlStyleFullscreen];

[self presentMoviePlayerViewControllerAnimated:_mpPlayer];

CGSize screen = self.view.frame.size;
_playerRect = CGRectMake(0, 0, screen.width, screen.height);
[self.view addSubview:_mpPlayer.view];
_babtorViewController = [[BabatorViewController alloc] initWithAPIKey:@"d035223d-8bba-40d2-bb13-5a22298250c6"];
_babtorViewController.suggestionsSize = 10;
[_babtorViewController setPlayer:self.mpPlayer pageId:@"someId"];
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

###removeBabatorRecommendations:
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

- (void)controller:(BabatorViewController *)controller didSelectVideo:(id<BBVideoParams>)videoParams {
    [self replaceVideoAndPlay:videoParams.url];
}

- (void)playNextSuggetion:(id<BBVideoParams>)videoParams {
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

```

[See Basic Demo](https://github.com/Babator/ios-demo-app)
