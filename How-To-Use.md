<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Using Babator SDK
=====

###To Import Babator & BabatorUI to main project

```
#import <Babator-iOS-SDK/Babator.h>
#import <BabatorUI/BabatorUI.h>
```
###Create BabatorViewController instance:
```
_babtorViewController = [[BabatorViewController alloc] initWithAPIKey:@"d035223d-8bba-40d2-bb13-5a22298250c6"];
_babtorViewController.suggestionsSize = 10;
[_babtorViewController addPlayer:self.mpPlayer.moviePlayer];
[_babtorViewController playerParentView:self.mpPlayer.moviePlayer.view];
 _babtorViewController.delegate = self;
[_babtorViewController loadBabatorRecommendationsInto:self];
CGFloat listY = self.mpPlayer.view.frame.size.height + self.mpPlayer.view.frame.origin.y;
CGFloat listHeight = screen.height - listY;
[self.view addSubview:_babtorViewController.view];
babtorViewController.view.frame = (CGRect){0, listY, screen.width, listHeight};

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