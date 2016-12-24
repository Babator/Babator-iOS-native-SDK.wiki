<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Babator SDK playback modes
=====

###The SDK can be running in one of tow modes:
#### Automatic mode: the SDK recommends next video/s and also playbacks a selected recommendation or auto-plays the next recommendation. 
#### Recommendations mode: the SDK recommends next video/s but does not handle its playback. the application does that.

#### Automatic mode is the default mode.

### Listen to Delegate Methods in automatic mode

```
- (void)didSelectDone:(BabatorViewController *)contoller {
    dispatch_async(dispatch_get_main_queue(), ^{
        [self.navigationController popViewControllerAnimated:YES];
    });
}

```

This delegate informs you that the user selected a video from the recommendations
```
- (void)controller:(BabatorViewController *)controller didSelectVideo:(id<BBVideoParams>)videoParams {

}
```

This delegate informs you that the video source is about to be changed
```
- (void) controller:(BabatorViewController *)controller willChangeSource:(id<BBVideoParams>)videoSource {

}
```
This delegate informs you that the video source was changed
```
- (void) controller:(BabatorViewController *)controller didChangeSource:(id<BBVideoParams>)videoSource {

}
```

This delegate informs you that there are no more video sources to recommend
```
-(void) noRecommendationsForBabatorController:(BabatorViewController *)controller{
    NSLog(@"No recommendations for BabatorController");
}
```

```
- (void)playNextSuggetion:(id<BBVideoParams>)videoParams {

}
```


#### Recommendations mode
### set this mode
```
_babtorViewController.contentHandler = self;
```

### Listen to Delegate Methods in Recommendations mode
This delegate informs you about the next content you should play next when current ends
```
- (void)controller:(BabatorViewController *)controller shouldLoadRecommendation:(id<BBVideoParams>)videoParams{

}
```

This delegate informs you about the recomendation the user selected, which should be played now.
```
- (void)controller:(BabatorViewController *)controller didSelectRecommendation:(id<BBVideoParams>)videoParams{

}
```

[See Basic Demo](https://github.com/Babator/ios-demo-app)
