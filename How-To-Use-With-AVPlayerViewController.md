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
@interface AVViewController () <BabatorViewControllerDelegate>
```

### Add property declaration

```
@property (nonatomic, strong) BabatorViewController *babtorViewController;
```
###Create BabatorViewController instance (For AVPlayerViewController):
```
NSURL *mediaUrl = [NSURL URLWithString:@"http://download.itcuties.com/teaser/itcuties-teaser-480.mp4?source=babator"];
AVPlayer *player = [AVPlayer playerWithURL:mediaUrl];
    _avPlayer = [AVPlayerViewController new];
    _avPlayer.player = player;
    [self presentViewController:_avPlayer animated:NO completion:nil];
    [_avPlayer.player play];
    CGSize screen = self.view.frame.size;
    _playerRect = CGRectMake(0, 0, screen.width, screen.height);

    _babtorViewController = [[BabatorViewController alloc] initWithAPIKey:@"d035223d-8bba-40d2-bb13-5a22298250c6"];
    _babtorViewController.suggestionsSize = 10;

    //For better results, pageId should be unique per View (For example, it can be a category name)
    [_babtorViewController setPlayer:self.avPlayer pageId:@"UIVIEW_NAME_OR_CATEGORY_NAME"];
    [[NSNotificationCenter defaultCenter] removeObserver:self.avPlayer.player
                                                    name:AVPlayerItemDidPlayToEndTimeNotification
                                                  object:nil];
    _babtorViewController.delegate = self;

###viewWillDisappear:
```
- (void)viewWillDisappear:(BOOL)animated {
    [super viewWillDisappear:animated];
    [_babtorViewController removeBabatorRecommendations];
    _babtorViewController = nil;
    [_avPlayer.player pause];
    [_avPlayer removeFromParentViewController];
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
- (void)didSelectDone:(BabatorViewController *)contoller {
    dispatch_async(dispatch_get_main_queue(), ^{
        [self.navigationController popViewControllerAnimated:YES];
    });
}


```

[See Basic Demo](https://github.com/Babator/ios-demo-app)
